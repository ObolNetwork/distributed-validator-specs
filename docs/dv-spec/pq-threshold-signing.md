# Post-Quantum Threshold Signing Profile (Draft)

This document specifies how a distributed validator signs with threshold leanXMSS shares: what the DV middleware, the
validator client (VC) and the share's signer each do, and the rules that keep a leaf from ever signing two messages.

**Status: draft.** Nothing here is in a Charon release. Charon's development branch implements attestations in this
format, through an unreleased tlxmss branch. Formats and values may change until a public devnet runs them. Profile
identifier: `dv-prawns-v0`.

Scope:

- The roles, and why threshold coordination sits in the DV middleware
- Keys, the cluster lock pins and the leaf layout
- Round-1 instances, contexts and quorums
- Commitment proofs
- The VC to middleware surface, and the partial signature format
- Safety requirements, each with its owner: activation, one live history, recovery, reservation, phase 2, persistence
- One-offs in a cluster

Out of scope:

- The leanXMSS scheme itself, and the threshold construction (PRAWNS).
- The keystore format: the threshold keystore ERC draft, an ERC-8519 keystore with scheme
  `leanxmss-threshold-prawns-v0`.
- The signer request types. These are the upstream remote-signing API types `PQ_THRESHOLD_RESERVE` and
  `PQ_THRESHOLD_SIGN` (proposed), which carry the two phases for any threshold signer. This profile says how a
  distributed validator fills them.

## Terms and Notation

- `n`, `t`: operators and threshold (3-of-4 is the reference shape)
- `index`: an operator's 0-based share index; Charon's `share_idx` is `index + 1`
- Quorum `J`: a set of `t` operators, written as a bitmask with bit `index` set per member (`uint16`)
- Leaf `e`: a one-time key of the leanXMSS tree, `0 ≤ e < 2^32`
- `ρ`: the combined round-1 randomness for a leaf, 20 bytes
- `c_e`: the leaf's 20-byte commitment to its randomness, held in the public cache
- `K`: the number of QBFT rounds that carry round-1 shares; attempts are `1 … K`, one per QBFT round

## leanXMSS Format

| Item | Value |
|---|---|
| Public key | 40 bytes, `P ‖ root` (20-byte public parameter, then 20-byte Merkle root) |
| Signature | 2,264 bytes: `e ‖ R ‖ 80 chain values ‖ 32 siblings`, where `e` is the leaf index, 4 bytes big-endian |
| Message | 40 bytes: the 32-byte SSZ signing root followed by 8 zero bytes |
| Context | `leanXMSS:160-v1` followed by 3 zero bytes |
| Parameters | `N = 20`, `V = 80`, `W = 4`, target sum 160, `H = 32` (ethereum/lean-xmss `3b90ffe`, leanVM `bindings-v0.26.0`) |
| Threshold sizes | 20-byte round-1 shares, `ρ` and chain values |

## Roles

```
                      beacon API, selections, partials
 signer ◀── typed ──▶ validator client ◀──────────────────▶ DV middleware ◀── QBFT, shares, partials ──▶ peers
        reserve/sign                       duty data + header                │
                                                                              └──▶ beacon node
```

| | DV middleware | VC | Signer |
|---|---|---|---|
| Holds | the cluster lock, the public cache, round-1 shares in memory while a duty is in flight | nothing secret if it uses a remote signer | the share, the leaf record, slashing protection |
| Decides | duty data (QBFT), leaf allocation, which quorums to use | when to call, what to forward | whether to sign |
| Checks | partials, the combined signature | the duty-data root against the header | root, domain, slot, target, leaf, commitment proof, record, slashing history |
| Talks to | its VC, its peers, the beacon node | the middleware and its signer | its VC only |

**Why coordination sits in the middleware.** Agreement, leaf allocation, quorum choice and combining are cluster
concerns. The signer only runs the two phases any threshold share must run, and checks everything it is given. This
keeps the signer small, and it means no key holder listens on the internet: neither the signer nor the VC that calls
it. The signer answers only its local VC. The middleware never calls the signer, and the signer never calls the
middleware.

**One operator, one fault.** An operator's middleware, VC and signer count as one unit. The signer trusts its own
middleware for the decided duty data, and for nothing else. It checks `ρ` against a proven commitment, refuses a
second message at a used leaf, and recomputes the attestation leaf. A faulty middleware can make its own operator miss
duties. It can't make the cluster sign two messages at one leaf: the other operators' records and QBFT stop that.

## Keys and the Cluster Lock

Each operator holds a threshold keystore for each validator. The lock records, per distributed validator:
`xmss_pubkey`, `t`, `n`, `leaves`, `layout`, `anchor_epoch`, `cache_root` and, if the key has one, its VRF root. Every
node signs the lock, including a lock made by a trusted dealer. `cache_root` is the SSZ `hash_tree_root` of the public cache, which every operator validates in full
at the key ceremony.

The middleware is the lock authority. At startup it MUST:

1. verify every node's signature over the lock, and refuse a lock not signed by every node;
2. refuse keys whose origin doesn't match the configured mode: key generation by default, a dealer only when the
   operator selected it explicitly;
3. serve duties only for keys in the lock.

The signer (or the VC, if it holds the share) pins each key from its own keystore, which its operator's key
generation wrote after validating the full cache. A signer refuses a keystore without `cache.hash_tree_root` or with
a layout it doesn't implement, takes `anchor_epoch` from the network's configuration (the post-quantum fork epoch),
and opens the share without the cache. A signer MAY also check its keystore against the lock. If the two roots
differ, no commitment proof verifies, so no phase-2 part is released.

## Leaf Layout `orbit-v0`

| Leaves | Use | On the duty path |
|---|---|---|
| 0, 1, 2 | proof of possession, deposit binding, exit (the default one-off allocation) | never |
| 3 … 15 | spare one-off leaves | never |
| `2^24 + (e − anchor_epoch)` | attestation of target epoch `e` | yes |
| `2^30 + k·2^16 + counter` | counter classes (proposer, preferences, PTC) | disabled until the cluster has a certified allocation history |

- A key signs an epoch's leaf only in epochs where it is in the attesting set. Unused epochs cost leaves, not safety.
- The VC and the signer compute the attestation leaf themselves, and refuse any other, from anywhere.

## Round-1 Instances and Contexts

A round-1 instance is (instance type, slot). For each instance, attempt `r ∈ {1 … K}` (the QBFT round), and each
quorum `J` that contains the operator:

```
context(slot, r) = SHA-256( "threshold-leanxmss/v1"     # 21 ASCII bytes
                          ‖ pubkey                     # the 40-byte group key
                          ‖ u8(type code)              # 1 = ATTESTATION
                          ‖ u64le(slot)
                          ‖ u32le(r) )
share(e, J, r)   = round-1 share at leaf e, quorum J, context(slot, r)    # 20 bytes
```

- `K = 3` for `ATTESTATION`, so 3 attempts, one per QBFT round. There is no post-decision attempt.
- The signer derives every context itself. The middleware never sends one.
- The tag is the upstream one, `threshold-leanxmss/v1`. Charon's development branch uses it.

## Quorums

- At 3-of-4 each operator is in 3 quorums. Canonical order is ascending bitmask: operator 0 has 7, 11, 13; operator 1
  has 7, 11, 14; operator 2 has 7, 13, 14; operator 3 has 11, 13, 14.
- Round-1 shares are concatenated in canonical order.
- At signing time the middleware lists every quorum that contains the operator, in its own preference order. The VC
  asks the signer for all of them at once, and sends the blocks in that order.
- The middleware combines the first complete quorum and verifies the result as a normal leanXMSS signature.

## Commitment Proofs

The signer must check `ρ` against `c_e` before phase 2. The full cache is about 81 MB for an eight-week key and 1.5 GB
for three years, which no VC or signer should need. So the middleware returns each leaf's commitment with an SSZ
proof against `cache_root`.

The check for leaf `e` (the threshold keystore's cache format is normative):

1. From `leaves`, compute the total leaf count `L` and the 0-based position `k` of `e` across the concatenated
   ranges. Refuse a leaf outside the ranges.
2. `node = SHA-256(rows_root ‖ c_e zero-padded to 32 bytes)`.
3. Hash up through exactly `d = ⌈log2 L⌉` branch nodes, bottom-up, using bit `i` of `k` for the side. Continue with
   the zero-subtree roots of heights `d … 31`, mix in `L`, then compute `SHA-256(header root ‖ node)`. The header root
   comes from trusted fields: scheme, parameter set, ranges, `P` and the root.
4. The result MUST equal `cache.hash_tree_root`. Refuse a wrong branch length or a malformed node.

A proof is `52 + 32d` bytes: 532 bytes for an eight-week `orbit-v0` key (`d = 15`). The signer takes it as the
upstream witness type `leanxmss_threshold_commitment`: `c_e ‖ rows_root ‖ branch`.

- A verified commitment stays fixed for its leaf.
- An unsolicited proof grants nothing. Without a proof, phase 2 can't run.
- Proofs never travel in headers.
- A signer MAY instead verify the full cache once at provisioning and keep the commitments sealed (about 6.2 MB for
  three years); it then needs no proofs.

## VC to Middleware Surface

The middleware serves these routes on its normal validator API, which only its VC reaches. Every response to them
carries `Cache-Control: no-store`. The middleware answers the VC's validator and duty lookups for the cluster's keys
itself: the cluster's validators only, and no duty class it can't run as a distributed validator. Every other
beacon-API route passes through as usual.

**Selections.** At slot 20 of epoch E, the VC reserves every duty of E + 1 with its signer, then posts the round-1
shares:

```
POST /eth/v1/validator/distributed_validator_selections
[{"validator_index":"1234","duty":"ATTESTATION","slot":"1205763","leaf_index":"16814896",
  "randomness_shares":["0x<60 B, r=1>","0x<60 B, r=2>","0x<60 B, r=3>"]}]
```

`randomness_shares` has exactly `K` entries, attempts 1, 2, 3 in that order, attempt `r` at index `r − 1`. To
refetch a missing proof, the VC replays the identical full entry. The middleware checks the share cutoff and its
restart eligibility first, so a replay can be refused as late; a late or refused entry still returns the matching
proof. The proof result is separate from whether the shares were accepted. After the decision no new shares are
taken.

One result per entry, matched by `validator_index` and `leaf_index`:

```
{"validator_index":"1234","leaf_index":"16814896",
 "commitment":"0x<20 B>","proof":{"rows_root":"0x<32 B>","branch":["0x<32 B>", "…"]}}
```

**Decided data.** `GET /eth/v1/validator/attestation_data` returns the standard body plus one header:

```
Eth-DV-Selections: {"signing_root":"0x<40 B>","selections":[{"validator_index":"1234","leaf_index":"16814896","rho":"0x<20 B>","quorums":["13","7","11"]}]}
```

The VC recomputes the signing root from the body, and treats the whole header as no selection if it differs. The
middleware forms `rho` from the decided COMMITs, and from matching COMMITs outside the decision certificate during a
short bounded wait. A validator still without `rho` is left out of `selections`; its duty is missed and the VC posts
nothing.

**Partials.** The VC submits the signer's phase-2 blocks in the `signature` field of
`POST /eth/v2/beacon/pool/attestations`, as a `PQ_PARTIAL_V1`. This is 2,264 bytes, the size of a leanXMSS
signature:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | `FF FF FF FF` (leaf `2^32 − 1`, which no key holds) |
| 4 | 4 | ASCII `PQDV` |
| 8 | 1 | version `1` |
| 9 | 1 | operator `index` |
| 10 | 1 | `q`, the quorum blocks (≥ 1) |
| 11 | 1 | `m`, the chains phase 2 opens |
| 12 | 4 | leaf index, little-endian |
| 16 | `q × (2 + 20m)` | per `J`: bitmask `u16le`, then 20 bytes per opened chain, ascending chain index |
| rest | — | zero |

If the blocks don't fit in one partial, the VC sends the rest in supplementary partials right after.

**Signer discovery for a keyless VC.** A VC that calls a remote signer needs the operator's zero-based share index to
pack the partial and check the listed quorums, and it can't infer that from the group key. The operator provisions a
public mapping of each group key to its signer endpoint and share index. For the devnet, `t` and `n` are fixed (3-of-4).
The VC never needs the secret keystore.

## Filling the Upstream Signer Types

The upstream threshold extension is optional; a whole-key signer only needs the core `ATTESTATION` type.

| Upstream field (threshold extension) | Filled from |
|---|---|
| URL key | the group public key; the signer endpoint and share index come from the public operator mapping |
| `PQ_THRESHOLD_RESERVE` `instance_type`, `slot` | the duty (one reserve call per duty) |
| reserve `attempts` | `[1, 2, 3]` |
| reserve response `leaf` | checked against the `orbit-v0` formula computed by the VC |
| reserve response `shares` | posted as `randomness_shares`, one string per attempt |
| `PQ_THRESHOLD_SIGN` attestation | the typed attestation built from the body the middleware served |
| `rho`, `quorums` | the `Eth-DV-Selections` entry |
| `commitment_proof` | `commitment` and `proof` from the selections result, as `c_e ‖ rows_root ‖ branch` |
| sign response `leaf`, `blocks` | leaf checked; blocks packed into `PQ_PARTIAL_V1` in the same order |

## Safety Requirements

Each safety outcome appears once, with the component that enforces it. MUST marks a property a test can check.
"Signer" means whichever component holds the share: the VC, or a remote signer it calls with the upstream types. Where
this page and the upstream remote-signing API restate a rule (the round-1 context, the order of the phase-2 checks),
the upstream text is normative and this page adds only the DV values.

1. **Approved shares.**
   - The signer MUST check the decrypted share against the keystore's clear fields and enforce the shape, the operator
     index, the key, its ranges, the layout, the network and signing domain, the anchor epoch and the authenticated
     cache root. It MUST refuse any of these supplied by a request.
   - The provisioner (the tool that produced or approved the share) activates a share only after the lock is agreed,
     or after verifying an import against a lock signed by every node.
   - The middleware verifies the lock, its signatures, the origin and the membership (above).
2. **One live history per share.**
   - The signer MUST serialise access per share, keep one authoritative state, and refuse raw-root requests and duty
     classes the profile doesn't enable.
   - The operator keeps the share out of the middleware's reach, runs one live copy, and retires any previous writer,
     including a resumed VM, before a takeover. A local file lock can't prove that globally.
3. **Recovery.**
   - With lookahead one, the signer MUST cap every target at `L + 1` on every run, including a continuous one, so a
     later recovery can bound what was used.
   - On a start where it can't establish continuity of its state and exclusive ownership, it MUST allow a target only
     if `C + 3 ≤ target ≤ L + 1`, with `source ≥ C + 1` when voting, and any higher existing restriction. `C` and `L`
     are epochs from a fresh upper time bound at boot and a fresh lower bound at use.
   - It MUST never initialise over unknown history, MUST preserve higher floors, exhausted states and the slashing
     history, MUST treat an imported history as a lower bound, and MUST refuse on uncertain time.
   - A signer that can't recover stays locked until it is safely reprovisioned.
   - The operator provides trustworthy time and ownership. The middleware has its own consensus restart barrier.
4. **Reservation.**
   - The signer MUST derive the covered leaf and the contexts itself, check the slot and epoch, and persist the
     leaf → instance binding before returning any round-1 share. It MUST refuse a leaf bound to another instance.
     Repeats of the same request are deterministic.
   - The VC obtains the duty assignment and maps validators to keys. The middleware checks incoming entries and
     releases shares only when eligible.
5. **Phase-2 authorisation.**
   - The signer MUST match the reservation, the typed object, the slot, the target, the domain and slashing
     protection, MUST check that every listed quorum has `t` members including this operator, and MUST verify the
     leaf's commitment (by proof, or sealed) and `ρ` against `c_e` before releasing any part. No phase-2 part is
     released on a failed commitment check.
   - The VC checks the body against the header's root, and the correlation of the returned blocks. The middleware
     decides the data, selects quorums, serves proofs and combines.
6. **Persistence.**
   - The signer MUST commit one root, stable retry inputs and vote protection crash-safely before any output. At most
     one distinct root can win at a leaf; two concurrent calls may both fail. It MUST refuse on ambiguous state.
     Retries of identical inputs, and further listed quorums, are deterministic.
   - The VC submits only successful results.

A refusal preserves the signer's prior state. A request rejected before reservation creates no binding.

**Leaf record (illustrative).** tlxmss keeps one record per layout partition: a base `b`, a window `b … b + 63` with a
used bit and root per leaf, and the last (leaf, root). Leaves below the base are closed; a used leaf re-opens only for
its own root. Slashing protection is separate from the record, and both must pass. Other designs are fine if they
meet the requirements above.

**Interchange (optional).** Records may move as EIP-8559 files (format version `6`, `used_leaf_ranges` per key), with
the signer stopped. An import is a union, never a replacement, and is followed by a recovery. There is one file per
share: `pubkey` is the group key at every operator, so another operator's file can miss leaves your share used.

## One-Offs in a Cluster

The proof of possession, the deposit binding and the exit are signed in a short cluster ceremony, or offline, never
on the duty path. Their `ρ` is formed at key generation, because a one-off leaf's message is fixed by its kind. Cold
signing is then a single pass. A ceremony may write an EIP-8559 file per share covering the leaves it signed; this
is offline tooling, outside online conformance. The
deposit binding and the exit have no consensus-layer consumer yet, so tools treat them as conditional.

## Conformance Vectors (To Come)

`test_vectors/pq-threshold/`, at the leanXMSS pin above:
- context bytes;
- shares per (leaf, `J`, context);
- phase-2 outputs per (leaf, root, `J`, `ρ`);
- `PQ_PARTIAL_V1` for `q = 1, 2, 3`;
- selections request and result JSON, with good and altered proofs;
- the header;
- upstream reserve and sign request and response pairs.
