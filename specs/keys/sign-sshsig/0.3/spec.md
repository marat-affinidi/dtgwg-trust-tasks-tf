---
slug: keys/sign-sshsig
version: "0.3"
extends: "0.2"
title: "Keys — Sign SSHSIG"
summary: "A producer obtains an SSHSIG signature — the format git uses for SSH commit and tag signing — over a message digest, from a key the custodian holds, without the private key leaving the custodian and without the custodian becoming a general signing oracle."
status: draft
targetFrameworkVersion: "0.7.0"
category: key-management
keywords:
  - keys
  - signing
  - sshsig
  - ssh
  - git
  - commit-signing
  - custody
parties:
  - role: Producer (the party wanting a signature)
    requirement: REQUIRED
    member: issuer
  - role: Key custodian
    requirement: REQUIRED
    member: recipient
proofRequirement:
  request: REQUIRED
  response: RECOMMENDED
  rationale: >-
    The request asks a custodian to exercise a private key on the producer's say-so, and the
    signature it obtains is a durable artefact — a signed commit is relied on by every later
    clone of the repository, by parties who never saw the exchange. Where the transport does
    not already authenticate the producer, the proof is the only thing standing between the
    key and anyone who can reach the custodian.
issuedAtRequirement:
  requirement: REQUIRED
  rationale: >-
    Signing acts with the key holder's authority and produces evidence that outlives the
    exchange. A request that cannot be placed in an acceptance window could be re-presented
    to obtain the same signature again; SPEC §7.2 item 11 can only absorb a duplicate inside
    a bounded window.
sideEffects:
  level: none
  rationale: >-
    No stored state changes. The custodian reads a key record, signs, and returns the
    signature. The signature is durable and externally verifiable, so the operation is not
    repeatable-without-consequence in the way a read is — but nothing at the custodian moves.
exposure:
  discloses: none
  ingests: metadata
  actsAsSubject: true
  rationale: >-
    The custodian exercises the named key's private half, producing a signature that verifies
    under that key's public half. Nothing is disclosed to the producer beyond the signature. What the
    request carries in is a digest and a namespace — never the signed message — so the custodian
    learns that a key signed *something* under a namespace at a time, and nothing about what.
retention:
  class: transient
  rationale: >-
    Nothing about the request needs to survive the exchange except whatever audit line the
    deployment keeps. The digest is not a secret, but it is a stable identifier of the signed
    message, so an audit line that records it links the custodian's records to the artefact.
errorCodes:
  - code: keys:notFound
    meaning: No key this producer may act on carries the named `keyId` in the namespace the request names. See [category conventions](../../_shared/0.2/CONVENTIONS.md#1-family-error-codes).
    retryable: false
  - code: keys:invalidArgument
    meaning: A payload member is well-formed against the schema but unusable for this request — the `messageHash` length does not match `hashAlgorithm`, or `algorithm` is incompatible with the key's `keyType`. See [category conventions](../../_shared/0.2/CONVENTIONS.md#1-family-error-codes).
    retryable: false
  - code: keys/sign-sshsig:failedPrecondition
    meaning: The named key exists but its `status` is not `active`, so it cannot sign.
    retryable: false
related:
  - keys/sign
  - keys/export-secret
  - keys/show
---

## Abstract

The **Keys — Sign SSHSIG** Trust Task lets a *producer* obtain an [SSHSIG](https://github.com/openssh/openssh-portable/blob/master/PROTOCOL.sshsig) signature from a key held by a *key custodian*. SSHSIG is the format `ssh-keygen -Y sign` produces and git verifies for SSH-signed commits and tags (`gpg.format = ssh`). The producer sends a digest of the message and the namespace; the custodian builds the SSHSIG signed-data structure itself, signs it, and returns the raw signature. The producer assembles the armoured signature from that and the public key it already has; for a composite algorithm, from two such answers and two public keys.

Two properties follow, and they are the reason this is a task of its own rather than a use of [`keys/sign`](../../sign/0.2/spec.md):

- **The private key never leaves the custodian.** A producer that previously had to take the key out ([`keys/export-secret`](../../export-secret/0.2/spec.md)) to sign a commit can sign without holding it, so a compromised producer can sign while its entitlement lasts but never keeps a key.
- **The custodian is not a general signing oracle.** It signs only bytes it has built, and every one begins with the SSHSIG magic preamble, so a signature obtained here verifies as an SSHSIG signature in the named namespace and as nothing else — not a JWS, not a Data Integrity proof, not an SSH authentication. For a composite algorithm the claim is narrower, because what the custodian returns is one half: see [What a half is](#what-a-half-is). A custodian can therefore grant this task to a producer it would never grant `keys/sign` to.

## Status of this Document

This specification is a **draft** ([SPEC §5.3](/SPEC.md#53-maturity-levels)). It targets framework version 0.7.0 and may change without a version bump while it remains a draft ([SPEC §5.2](/SPEC.md#52-compatibility-rules)).

## Changes from 0.2

- `algorithm` admits **`ML-DSA-44-Ed25519`** and **`ML-DSA-87-ES384`**, the composites SSH names `ssh-mldsa44-ed25519` and `ssh-mldsa87-p384` ([draft-ietf-sshm-composite-sigs-01](https://datatracker.ietf.org/doc/html/draft-ietf-sshm-composite-sigs-01)). A request still names one key, and the custodian returns that key's half of the composite signature: see [Composite algorithms](#composite-algorithms).
- `targetFrameworkVersion` is 0.7.0 (was 0.6.0).
- Nothing else changes. An appended enumeration value only adds, so every 0.2 document is a 0.3 document and this version declares `extends: "0.2"`. `0.2` remains published.

## Changes from 0.1 to 0.2

Free-standing key names are scoped to their owner ([category conventions §6](../../_shared/0.2/CONVENTIONS.md#6-key-identifier-scope)), and the custodian no longer tells a producer which keys it may not reach exist:

- Request **`keyOwner`** (optional DID) is added. Without it, a `keyId` that is not a DID URL resolves in the producer's own namespace and nowhere else; with it, in the named owner's. It grants nothing: the custodian decides whether the producer may act on the key it finds exactly as before. A DID URL `keyId` names its key on its own, and a request carrying both is refused with `keys:invalidArgument`.
- A key that exists but that this producer may not act on is answered **exactly** as a key that does not exist ([§6.4](../../_shared/0.2/CONVENTIONS.md#64-answering-a-name-the-producer-may-not-reach)). `permissionDenied` remains only for a producer that may not use this task at all, decided before any key is looked up.
- The shared `KeyRecord` is pinned at `_shared/0.2`, which adds `owner`.

Breaking on the wire — the meaning of a bare `keyId` changes — released as a `MINOR` increment under [§5.2](/SPEC.md#52-compatibility-rules)'s `draft` allowance. `0.1` remains published. This version does not declare `extends`: a consumer of `0.1` that ignored `keyOwner` would resolve the name in the wrong namespace, so `keyOwner` must never be silently dropped.

## Conformance

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY** and **OPTIONAL** in this document are to be interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14) when, and only when, they appear in all capitals.

A conforming producer and consumer satisfy [SPEC §7.1 and §7.2](/SPEC.md#7-minimum-requirements) in addition to the requirements stated here.

A conforming **producer** **MUST**:

1. Emit a *Trust Task document* whose `type` is `https://trusttasks.org/spec/keys/sign-sshsig/0.3`, with itself as `issuer` and the custodian as `recipient`.
2. Compute `messageHash` as the `hashAlgorithm` digest of the exact message to be signed — for git, the bytes git passes to its `gpg.ssh.program` — and encode it as base64url without padding.
3. Assemble the SSHSIG blob from the returned `signature`, the key's public half, and the `namespace` and `hashAlgorithm` it sent, as `PROTOCOL.sshsig` defines; for a composite algorithm, from the two halves and the two public keys, as [Composite algorithms](#composite-algorithms) describes. The producer obtains the public key independently (from the key holder's DID document, or [`keys/show`](../../show/0.2/spec.md)), and **SHOULD** verify the signature against it before using it.

A conforming **consumer** (the key custodian) **MUST**:

1. Validate the document per [SPEC §7.2](/SPEC.md#72-consumer-requirements).
2. Refuse with `permissionDenied` ([SPEC.md §8.3](/SPEC.md#83-standard-error-codes)) only a producer that may not obtain SSHSIG signatures at all, a decision made before any key is looked up. Resolve `keyId` in the namespace [category conventions §6.3](../../_shared/0.2/CONVENTIONS.md#63-naming-a-key-in-a-request) names: the producer's own, or `keyOwner`'s where it is present. Decide, from its own policy, whether **this producer may use this key for SSHSIG signing in this namespace**; where it may not, refuse with `keys:notFound`, indistinguishably, a `keyId` the named namespace does not hold and one it holds that this producer may not act on: the same code, the same message, and no difference in timing a custodian can avoid ([category conventions §6.4](../../_shared/0.2/CONVENTIONS.md#64-answering-a-name-the-producer-may-not-reach)). See [Authorization](#authorization).
3. Refuse a key whose `status` is not `active`, with `keys/sign-sshsig:failedPrecondition`.
4. Refuse with `keys:invalidArgument` an `algorithm` the key's `keyType` cannot perform, and a `messageHash` whose decoded length is not the output length of `hashAlgorithm` (32 bytes for `sha256`, 64 for `sha512`).
5. Build the signed data **itself**, exactly as below, and sign that or, for a composite algorithm, the composite message it builds from it. It **MUST NOT** sign any byte string supplied by the producer other than as the `H(message)` field of this structure.
6. Return the raw signature under the `#response` variant, and **never** the private key or any encoding of it.

### The signed data

The custodian signs this structure, with `string` encoded as in [RFC 4251 §5](https://www.rfc-editor.org/rfc/rfc4251#section-5) (a `uint32` big-endian length followed by that many bytes):

```text
byte[6]   MAGIC_PREAMBLE   "SSHSIG"
string    namespace        payload.namespace, as ASCII
string    reserved         empty
string    hash_algorithm   payload.hashAlgorithm, as ASCII
string    H(message)       the decoded bytes of payload.messageHash
```

For `EdDSA` the signature is Ed25519 over those bytes. For `ES256` it is ECDSA P-256 with SHA-256 over those bytes — the hash `ecdsa-sha2-nistp256` prescribes — returned in the 64-byte JOSE `r || s` form.

A custodian **SHOULD** record each request — producer, key, namespace, and the digest — in an audit trail. The signature is durable; a custodian that cannot say afterwards who asked for it has lost the only record that would distinguish authorized use from compromise.

### Composite algorithms

A composite SSH signature is two signatures, by two keys, over one message. A request names one key, so the producer sends two requests that differ only in `keyId` (and `keyOwner`), one per key, and the custodian returns one half for each.

For `ML-DSA-44-Ed25519`, with `M` the signed data above, the custodian builds

```text
M' = "CompositeAlgorithmSignatures2025" || "COMPSIG-MLDSA44-Ed25519-SHA512" || 0x00 || SHA-512(M)
```

(the two ASCII strings without terminators; `0x00` is the one-byte length of an empty context), as [RFC 10073](https://www.rfc-editor.org/rfc/rfc10073) §3.2 defines it with the prefix of §2.2 and the label of §6, the construction [draft-ietf-sshm-composite-sigs-01](https://datatracker.ietf.org/doc/html/draft-ietf-sshm-composite-sigs-01) §4.2 uses, and signs `M'` with the named key according to its `keyType`:

- an `mldsa44` key: ML-DSA-44 ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)) over `M'` with the context string `COMPSIG-MLDSA44-Ed25519-SHA512`, 2,420 bytes;
- an `ed25519` key: Ed25519 over `M'`, 64 bytes.

OpenSSH makes the ML-DSA half with fresh randomness, so it differs on every request for the same message; the Ed25519 half does not.

Any other `keyType` is refused under item 4. The producer assembles the SSH signature `string "ssh-mldsa44-ed25519" || string (mldsa44_sig || ed25519_sig)` and the SSH public key `string "ssh-mldsa44-ed25519" || string (mldsa44_pk || ed25519_pk)` (1,312 and 32 bytes).

For `ML-DSA-87-ES384` the construction is the same with the label `COMPSIG-MLDSA87-ECDSA-P384-SHA512` in both places:

```text
M' = "CompositeAlgorithmSignatures2025" || "COMPSIG-MLDSA87-ECDSA-P384-SHA512" || 0x00 || SHA-512(M)
```

- an `mldsa87` key: ML-DSA-87 over `M'` with the context string `COMPSIG-MLDSA87-ECDSA-P384-SHA512`, 4,627 bytes;
- a P-384 ECDSA key: ECDSA P-384 with SHA-384 over `M'` (the hash RFC 10073 §6 names; the SSH draft names none), returned in the 96-byte `r || s` form, not the DER form the JOSE draft uses.

The producer assembles the SSH signature `string "ssh-mldsa87-p384" || string (mldsa87_sig || mpint r || mpint s)` and the SSH public key `string "ssh-mldsa87-p384" || string (mldsa87_pk || string Q)`, with `mldsa87_pk` 2,592 bytes and `Q` the uncompressed P-384 point, 97 bytes (`0x04 || X || Y`).

[`keys/_shared`](../../_shared/0.5/key-record.schema.json) defines no P-384 `keyType` yet, so no key a custodian of this family holds can make that half, and a request naming any other key with this algorithm is refused under item 4. The value is admitted to cover both algorithms of the SSH draft. Its construction here has not been tested against any SSH implementation: OpenSSH 10.6 implements only `ssh-mldsa44-ed25519`. A custodian that serves this task is not thereby required to hold `mldsa87` or P-384 keys.

A later version may add further composites, each as its own `algorithm` value with its own label.

#### What a half is

A half is not an SSHSIG signature, and no SSH tool accepts one alone. The Ed25519 or ECDSA half is an ordinary signature over `M'` under its key. The two halves together verify as an SSHSIG signature in the named namespace. `M'` has the same form wherever RFC 10073 is used, with an empty context in SSH, so what keeps the pair from verifying over a message of another protocol is that `M` begins with the SSHSIG preamble and that SHA-512 resists collisions.

Halves need not come from the same pair of requests: the ML-DSA half of one answer and the Ed25519 half of another, for the same message, assemble into a valid signature. The scheme is not strongly unforgeable (RFC 10073 §9.2.2; SSH draft §7).

Both sources forbid using a component key on its own or in a second pair (RFC 10073 §9.3; SSH draft §7). This version gives a custodian no way to tell a component key from any other `ed25519` or `mldsa44` key.

## Authorization

The authority is **standing over the key's scope**: the custodian has recorded this producer as entitled to act on the scope the key belongs to. A producer with no standing to use this task is refused with the framework's `permissionDenied`; one that has it, but not over the key the request names, receives `keys:notFound` ([Conformance](#conformance) item 2).

Where that entitlement is expressed as a device capability, the registered value is **`signSshsig`** (`sign-sshsig` in the `0.1` casing) — see `Capability` in [`device/_shared`](../../../device/_shared/0.2/device-binding.schema.json). It is deliberately narrower than `sign`. A producer granted `sign` can obtain a signature over any bytes, and so over anything the key could ever be asked to vouch for; a producer granted `signSshsig` can obtain only SSHSIG signatures. A custodian **MUST NOT** require `sign` for this task — that would force every git signer to hold the general oracle, which is the grant this task exists to avoid — and granting `signSshsig` confers no other capability. A custodian **MAY** accept `sign` in place of `signSshsig`, since the general grant already confers strictly more.

Entitlement is necessary and not sufficient. A custodian **MAY** further restrict:

- **the namespace** — a key provisioned for commit signing has no business signing under `file`, and a deployment that says so keeps a stolen credential from producing signatures for anything but commits;
- **the rate** — a daily quota per key or scope bounds what a compromised producer can obtain before its entitlement is withdrawn.

Neither restriction is something the producer can satisfy by presenting more identity: verifying the `issuer`, the transport identity or the `proof` establishes *who* asked ([SPEC §7.2 item 10](/SPEC.md#72-consumer-requirements)), never that they may.

## Definitions

* **Producer.** The party requesting the signature; identified by `issuer`. For git, the program configured as `gpg.ssh.program`.
* **Key custodian.** The party holding the private key and performing the signing; identified by `recipient`.
* **`keyId`.** The key to sign with, as described by [`keys/show`](../../show/0.2/spec.md). Chosen by the producer from the keys it is entitled to.
* **`algorithm`.** The signature algorithm. `EdDSA` (`ssh-ed25519`) and `ES256` (`ecdsa-sha2-nistp256`) are JOSE identifiers. The composites `ML-DSA-44-Ed25519` (`ssh-mldsa44-ed25519`) and `ML-DSA-87-ES384` (`ssh-mldsa87-p384`) are the names [draft-ietf-jose-pq-composite-sigs-07](https://datatracker.ietf.org/doc/html/draft-ietf-jose-pq-composite-sigs-07) proposes for the pair, not yet registered, and are used here only to select the pair and its label: a response carries one component signature, not a JOSE composite signature. Chosen by the producer to match the key, or, for a composite, the pair of keys the named key is one of.
* **`namespace`.** The SSHSIG namespace. Chosen by the producer (`git` for commits and tags); the custodian may refuse one its policy does not allow.
* **`hashAlgorithm`.** `sha256` or `sha512`, the digest applied to the message. git uses `sha512`.
* **`messageHash`.** The digest itself. The message never travels.

## Request

The producer sends the request to the custodian; its payload validates against the top-level schema in [`payload.schema.json`](payload.schema.json).

### Signing a git commit with an Ed25519 key

```json
{
  "id": "urn:uuid:5f0c2a7e-3d41-4b8e-9a6f-1c2d3e4f5a61",
  "type": "https://trusttasks.org/spec/keys/sign-sshsig/0.3",
  "issuer": "did:example:alice-laptop",
  "recipient": "did:example:alice-custodian",
  "issuedAt": "2026-10-05T09:00:00Z",
  "payload": {
    "keyId": "did:example:alice#key-1",
    "algorithm": "EdDSA",
    "namespace": "git",
    "hashAlgorithm": "sha512",
    "messageHash": "ZNK6UR4HwIpHXYznMreGQrxQYoYkXyEqA9lXghSB8x0qCebX7kzmrrWkvpd-TTFuFZ7HD5DBVT80O19QxSt8FA"
  }
}
```

### One half of a composite signature, from an ML-DSA-44 key

```json
{
  "id": "urn:uuid:5f0c2a7e-3d41-4b8e-9a6f-1c2d3e4f5a63",
  "type": "https://trusttasks.org/spec/keys/sign-sshsig/0.3",
  "issuer": "did:example:alice-laptop",
  "recipient": "did:example:alice-custodian",
  "issuedAt": "2026-10-05T09:00:00Z",
  "payload": {
    "keyId": "did:example:alice#key-pq-1",
    "algorithm": "ML-DSA-44-Ed25519",
    "namespace": "git",
    "hashAlgorithm": "sha512",
    "messageHash": "QquJEaI9qbg5fa_h0lVxyIfjvoJoZ39_TEGH0ch7X0B22HMED4T4QSvx3yGQ4JUhdBqzltf8saDWip7lXaKTlg"
  }
}
```

The producer sends the same payload again with `keyId` naming the Ed25519 key, here `did:example:alice#key-2`, as request `urn:uuid:5f0c2a7e-3d41-4b8e-9a6f-1c2d3e4f5a65`. Each response carries its key's half in `signature`.

## Response

The custodian answers with the raw signature; the payload validates against the sub-schema reachable via `$anchor: "response"`. `keyId` and `algorithm` are echoed so a response separated from its request is still attributable. Failures (`permissionDenied`, `keys:notFound`, `keys/sign-sshsig:failedPrecondition`, `keys:invalidArgument`) use `trust-task-error` ([SPEC §8](/SPEC.md#8-error-responses)), not the `#response` variant.

### The signature over the commit

```json
{
  "id": "urn:uuid:5f0c2a7e-3d41-4b8e-9a6f-1c2d3e4f5a62",
  "type": "https://trusttasks.org/spec/keys/sign-sshsig/0.3#response",
  "threadId": "urn:uuid:5f0c2a7e-3d41-4b8e-9a6f-1c2d3e4f5a61",
  "issuer": "did:example:alice-custodian",
  "recipient": "did:example:alice-laptop",
  "issuedAt": "2026-10-05T09:00:01Z",
  "payload": {
    "keyId": "did:example:alice#key-1",
    "algorithm": "EdDSA",
    "signature": "qQkWdYdoux5DnKSW0G1nIGQMrGC2L1RJkfuq9nrNuuAlU8hFazUPwKWlS3A68WWHs0DQxVbPl2GXjPUJdSIPBQ"
  }
}
```

The example is real: `ssh-keygen -Y sign -n git` produced it over the commit text whose SHA-512 is the request's `messageHash`, with the Ed25519 key whose public half is `HIZTeh5BcFIwYJ8AQ9_NgxmdwQpC7THQ8r4CnPDRs0I` (base64url). A custodian implementation can check its signed-data construction against it.

The producer wraps that signature as `string "ssh-ed25519" || string signature`, places it with the public key, namespace and hash algorithm in the SSHSIG blob, and armours the blob between `-----BEGIN SSH SIGNATURE-----` lines — the output `ssh-keygen -Y sign` would have produced.

### The two halves of a composite signature

The ML-DSA-44 key's half, 2,420 bytes:

```json
{
  "id": "urn:uuid:5f0c2a7e-3d41-4b8e-9a6f-1c2d3e4f5a64",
  "type": "https://trusttasks.org/spec/keys/sign-sshsig/0.3#response",
  "threadId": "urn:uuid:5f0c2a7e-3d41-4b8e-9a6f-1c2d3e4f5a63",
  "issuer": "did:example:alice-custodian",
  "recipient": "did:example:alice-laptop",
  "issuedAt": "2026-10-05T09:00:01Z",
  "payload": {
    "keyId": "did:example:alice#key-pq-1",
    "algorithm": "ML-DSA-44-Ed25519",
    "signature": "fBHCAByNcUyRsImME6OYUQ-vtRayanh3aqSm9Ng6JGf9iJI2RyscpJZnnVR-shWJtAP12zkvGUW6AbjGBXWH7D86UuACoFAecanUp0WPT7AAEhAFQQorD9Ym83jVrIlqhmvx-b32WrpveLoMvTO2RxatoyLwS7vsqUtTjxghxaMGLNoADGVXPhHYRxRZUhT0z1jlKZSLjOR53Psq_FH9VpLr9gheC3dSTrYJX-EzXXTiP21dqMO2nQFeI_EOYGY6lMHKVnWoRlpc0OFm9ZsYZR1br4-9K1qo82fTlbTZoAuKPKyfc94O2RtYmRgTfAX5nZD3hBaqJK-bvkstRXRTZINQ8IkslWaJUFFbE8x8fyUNGYv68_gpNaykOhxYtU_THHqXs3X31yL4muv1QmBNjyntJaobivpwV8nu8mkod7XAlXXCzVGLS6PesGareBuKHF77qJxxTbbX4MLT5UWGZZ1kDjfuDOiJRy0YiaNzXPc4HiV1F7qPk0MM45VyEk9gOUCXU7M8BuT2euH7sfVncmIrRSmFEEHbtJ4KyeqYSVfdoA-GYW2gebfpYRNO3DjOrl6TaEkCl8HOBFJ4Uzwy_GSzdRf-4zdcTSGtEKXRvnB1XH85HkD03qgBDFZSnzphYyKFbjlYzaaKU5IFE6x0vK8KxQ9EtpOcxQbeJFsr-8IabmMkP61OKgTt_L4ZiyzTnQ4_Fx282gh4KhiH4JXUCVDthDf6qWfkuwY7rxIFurGIMbIwD5UoAU0Zw-OVUm4DVGeA1BTF8OkOHjm9_rMscXN38Txbt9dDI3xOOgY8O7I2FQfmEr1Lt3p3gqDwG0bFAJphTjhc3Ud0jVCfYcBC8DebE34XQbS7_VqFT_C-Wk9-FDcM2ITT1zBKmEGzGM16V1VfxS9p84sgAdyLJsxzRVDB1Q6uN3ddSk4gCdSL874h8JEg9IwRnFaO2rKKJgM2AzEknI2Rbr2reQHeAc1wkYW7-v8MhgUpPKgtDhEoi7XBv4eJLZmJeSiMDZ8jNYTfyhpliEpR4R-H3C7-o-YFr15KmDtK0SpE9xU6ioFMAsZwUaVX_VToxrAjBVqxY7uG72n7IqkC9dIjlgRtn8IA6ec_nVoR0VlRRpV9hVGBO4Rx5Wj6Nfl-SDspi262kaSDyPeMRx_NVpXJaD_A-sVwdYkIWzCKtNz4hdOF5UMOTIHoiEpUDB1m3Z7QbuLjvffbroaJdU4K_MjJ2a0uYPCDD0krV9gd6SyP5HKWMFsMX0CXrbgtcHlO-cLo5Y5EJOBrDvzzJ_oeCIwXrWSlL34p2w-agiWjGm5G8zfUJHR1t3pkUnRnb_Wz2Zp-zLI0-tPkjIZo8pVttZw8atpLPShlyf4KnGsmjcfqhdwFZOgFUy5mKyW3apgO9q0Xd4jsSm5MLIQ-3RKfJZIyyveQAL4LtD8zRwKtCEgQqqrGq8OXFnQEwK9lwlOLEmbjTsG5PUjPMDSG9DEoq1r7SAX81tByMHaVsks28foutxrhvzb2jk79HOPaZkwgrMI2hUwpC2M3RdbGdGCJEdkTxeP-G2y30Qw-7Z5c2CM4BoFmqEnPs063wfXMV_186iQ69TihbSSZgkAT19fwdH8LtuNSH1s97sAjbXi4LrTVdbj07OBLbcv2uOKMOgcegeuhmrLSxKQnjbf57oNcXrvI3PhiUkrgr-VSVnVEs_KzJfGZc3Lk0tGK7LX38P2LmTdFM6uALJP14vgKeaUNA13QbNM9ICBpFi3Q9Fv3OvRUSk2M-ZFj7yHdteZSr2g4-tW8hGwJPGXUWMh7mEEWAJNryTjWStJ3OlMq8DfIpMXyqnNKhOjtIkG6QlhF8Teio-o8Nd8sF0bgS4HL69kiPoajKPKKEQh5rcsaDgLDPdrVVzzp6ZOmFLzSLuYZUXRzB9z8_KY4AwFxG_3Z2u15Hh9_xtF5NB-yUnr5ZS1lX9gmIXWmgB4B8uptkz1ZMi6ZidJG_H6zbcUo1powK3E06wnNDPB4lsu1sMDRDuzxlHTOUnfeXMTEDKzqyfmcaq_TAoBMKpW2XM7UImcE4iekCQfAqD5B6Y75miOjBTK-UqNtWHcJYCQ2Iw968uOxQ0J3eElDQa9rVAVgFMeSPCbH3IrXzxgbiUAXbnUxkdBN9j8XWRD1gtY77s8LKG_cqkhqSmkZkM2AiSRdY3hyDuaFL3Jm2V5HYcYHDk1ZVriFPlrlpLxCcDoN35xzuO29c7l5U_jJ98N6_e5kg7q3C_MHKEIFZZTqITToL1N834eLnNzqrtOfyJfektgXYg9aXSUHYTSVkZ1nEITzt4tGq8EZnTBrVtk2Dp9kYLEf7zcM0R5SgvCl-p10KWTT3Pqh350CIG_aeHktyFPrWz1RrLQt9MlZ4s4_gLVnSGXCIrgSgZ7ecoZdjkTFLT2d5DGW6INNgUpc5FiwPSNu7v2nhp0WTIm3vaWXJ_MDlfszWeA6YhjckBPs67hle1j1R9aLMCR1BZhXrj5t0yRZXgxxAlmNdi1Jkvl38dzuLao5oOBsW_QvCdT5MbL1kjC6LxiU6Lq_05hBzW1htpLT_wRZXoV0nc1a_VHOD-2hed3EFz9nLiXrkTUIWKDjZ8P9R7ZC3W-__AYlJjpa9ei_rQH4tZJOh7j9OOOX5L5GSl6XJjPN1YGPe_hrJtjUWNkqVFtkIAn4is8Rv2DO7h1vhSxMO4hrwzYVNOf_HnRaMGoHWG0q9FzgBvlCKT-8Oh56YuUc5YJtehkpRV2gA1ujkbPlCNdGBRAhvS8STlJwaNEnjcFHt6Jgxa-4KXN8uY-m4kQTbCf81KoibcYJ1YSIGbgBADslh-8WT5hSvB2b-xCDM2RJnUgQccWYTf0K0-VvyXdndQ6L3ye1WmWTrC4Kfo33gsj6ssFEKkZ-EneLg64XIr8u9X8d6YPCtchhJ5RkhDA4_5Fmzl-ukrzlQtexyXWn8V9t79545I5-g5rKJ4_RMkVGOUtBEWuErquqWRwn9rc3kerGs4m-zIruGpggd5caMr6DRaIGVfDBxg88NFE6uLB-GoyZ8jjvGJxE65faWL__KBeFyH04LA6qJ-cD5-WnRQACfxDmkmWVsqqcaSllVxg3acwxU61t8zTFxlgpRkpbYmN7kJWuvQURIjlxlLrY3-ju8_b4_P8OLDU7Vl11d4yUl6Ciqaus5err7gEGCyw4PkdSWHiBnKKprry-2OLl6eoAAAAAAAAAAAAAAAsbL0U"
  }
}
```

The Ed25519 key's half, answering the second request:

```json
{
  "id": "urn:uuid:5f0c2a7e-3d41-4b8e-9a6f-1c2d3e4f5a66",
  "type": "https://trusttasks.org/spec/keys/sign-sshsig/0.3#response",
  "threadId": "urn:uuid:5f0c2a7e-3d41-4b8e-9a6f-1c2d3e4f5a65",
  "issuer": "did:example:alice-custodian",
  "recipient": "did:example:alice-laptop",
  "issuedAt": "2026-10-05T09:00:02Z",
  "payload": {
    "keyId": "did:example:alice#key-2",
    "algorithm": "ML-DSA-44-Ed25519",
    "signature": "n1x4tgRfSXUTxGMOxR36cVr6YdNee4ugIzVONz3aMoZPgvRaS8MddDXJX0e5O5kKkllSbo517xPCj-VInW8tBg"
  }
}
```

These are real too: `ssh-keygen -Y sign -n git` (OpenSSH 10.6) produced one `ssh-mldsa44-ed25519` signature over the commit text whose SHA-512 is the request's `messageHash`, and the two values are its halves. Each verifies on its own over `M'`, the first only with the label as the ML-DSA context string. The ML-DSA half can be verified but not reproduced, since OpenSSH signs it with fresh randomness. The public halves, base64url, are the Ed25519 key `hCx_UlqgRpPN97rA29QKeZ0TuuiRo8ChllSjoovMqSo` and the ML-DSA-44 key:

```text
qGNVGAw7rc89SKPkULwWcYD_ZO-MVo6NhOtN-7qsiaF0wjzAbgS94vMPl4aCXeQADQKUgWgi5rsub2aZExkOhqoayMNlxOQgrIXLJpzD5G-hgAR8IuiZKXxU7JOOyJWnU0ly8XnGAwMzm8_5jNisyRA-RaGq2qoVghqA9yDNlCZgutIBDS-i09-NszBPwdrRrG3LNCDMEDGmfTfza2UBy4aoFdtAPSu8oUj7fazj675Ml9lHmMfldY9v6Ka1hraa9U_JT8gwd05I9hzxYZVWX8GOFRBPojw5eY9NYzrRTJuYgZIk1jJ_2Kzhxsvz9a-wMsISSqGT0gWyv-8H4Vv_Jx4CzELHSNf4nnDDbDCGkYo-7kU_amKJVFJLzVljtuKVJ0TlxhmbyRJpp14KVDf2tRWnwHcJSB0hJhEquVLY5vaTwvpZQXVD1ZmOpOg6fAqcsU7xP0bq-FiZbvFBLjTluemZXB3-sOtmnfJYipS7LEcenqq_HHTPUtJ5QW87tV6n6nZnc46MTSdzCMp9K9kt0LJcQoxT4CYfnmLTy6rvpOSVxuJUW2_dCUdyRZZV9p69xzXxn3uHQJ9hP3b10Bnkp62BAmrw7dp25_XKSnGJ6eMYroepe1WS7O_UPvND9yza6lLM6Ajev6gtJbXZrcQYS8uV2dq-8W5jeyVwHm5PPdSG62VqKjJxLt_e6j8u5kWXHLHuHaYMGpPgcfvdJaOqSAgrUPtoZrFKN2rct0Ju5gTek2pqiflR_jBrCyxxi7fP3tzEa7K3o1EK1jiYuDcdu6IeC2jC_Jdrn9VTBs8k5_du7liMiA3tFiPWrRxS7i0hzLzYq3Ms4F9t2D7iHzzDfrDG1Yfl4CewaW1X13kRkXscrPxQoSfsZKUPygKbpwRxQEsucvqE-ss88Z-y3iUg3hYTjGmaBREWaXYvGXTrRZ6_g7iqGz2KJ-m7EvJrsN-MN4qAgOkDXy3-naSSf6wGdkD-wZysjaTE5XKXj8ek6j6LpQvisPFFC7K-R7Qc_a7X3QZzShq3CnQlE-3U9C1xDHxYHe8DGRHhDVwAA1B-YKSIpJBm2UoJZYYDRcY4D0OoBxWa4MBvAwjlyuY0mTtE6zSNKeTzl8n82Ajv-ml_puIYw5LVifg4q_TrUy8ey7S13v4Q7S-JGBrWQAekdL_td8j9uoH0Mur9m8nmrlJtGIzCwIvCnT8xI4j5QIbt7Uh2NH7vXl4NLxclMxRMFzQT7SMjMm1JQjDjNrEz_NPz4nEcmX7vSPHmgQ-ANfm79h8ZAXu0Q3Ac3wqJ-SZprYDdaRptk9H6xDtlFD1HX_EXxLjZmsNU85K7Z9sB8sAIU6q_2gPq_oCU93NQto5bLMYBY4LJKIn3CYbnyGdVOB2Lnu4zlu8Yv7qX70mhUYJvG2Q5XG47401ng7MxH5aYLhNpGpTRV3G0nt4-5Zc7nMe35pW1i1YEVMPWfHn_0OIpCbDaLQvTokuZ-8r_xjgv2uesFkXFkZFQnk4wa24x4MWZGbEBoa8L9uKv_obIRV0iwNF5Nuk21781379jZPc7GzVWg4nhl_ylVNgNKy3k0Xpko-EhcVtE_hiht6lxPrA42v8fGCuMZxFGb4qJeJPI4172RNlU8dDSzctD4NtQN9bwDr-ImEwmV7mf0CwX2MXwb-mwqRuM5NP2i0ql5rXHHnpAmZHFhk3MA0ZecwLWHTWNbTn2xU-7eNdCzGBFJ0nrIyNa6QwHMPmjisrxLS9thSNmtg
```

## Security & Privacy

### Data carried

The request carries a key identifier, an algorithm, a namespace and a digest; the response carries a signature and the echoes. No key material travels in either direction, and the message being signed — a commit object, naming its author, tree and message — does not travel at all. That is the smallest conforming request: every member is required and none is padding.

The difference from [`keys/sign`](../../sign/0.2/spec.md) is in what the custodian can know. There, it signs bytes it cannot interpret and so can apply no policy to them. Here, it knows exactly what it is signing — an SSHSIG statement, in a named namespace, over some message — and can refuse a namespace, rate-limit a key, and write a meaningful audit line, all without learning what the message was.

### Correlation

A signature verifies under the key's public half forever, and every signature made under one key is linked to every other; this is the purpose of commit signing, not a side effect of it. A key used for commit signing **SHOULD NOT** be used for anything else, which this task helps enforce: its signatures cannot be repurposed outside SSHSIG.

The digest is a stable identifier of the signed message. Anyone holding the message can recompute it, so an audit trail that records digests can be joined to the public repository it signed into — which is what makes it useful for incident response, and why it is also a record of the producer's activity. The sequence of requests — which keys, how often, when — is likewise a behavioural trace of the producer, available to the custodian without any message content.

### Retention

Transient at the custodian. Nothing is stored by the operation itself. A deployment that keeps an audit line **SHOULD** keep producer, key, namespace, digest and time, and nothing else; that is enough to answer "who signed this commit" after a compromise, and keeping more would be keeping data the task never needed.

### Consent/purpose

The purpose is exercise of an existing custody relationship: a producer already entitled over a key asks the custodian to sign a statement with it. Unlike `keys/sign`, the purpose is partly visible in the request — the namespace states what kind of statement this is — so a deployment can limit a key to one purpose structurally, by refusing the namespaces it was not provisioned for. Whether a particular signature also needs a human's approval is the custodian's policy, not something this specification declares.
