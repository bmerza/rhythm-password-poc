# Design Notes

## Goal

Explore a password mechanism where the entered secret is not only the character sequence, but also the typing rhythm.

## Threat / UX Model (PoC scope)

This PoC assumes a local or controlled experiment where:

- A user types a known base password.
- The system measures inter-key timing.
- The timing is quantized into coarse buckets to tolerate small human variation.
- The resulting rhythm signature is combined with the base password and passed through a KDF.

This is **not** presented as a hardened production authentication system.

## Data Captured

Per attempt:

- `base_password` (or its direct handling in-memory only)
- key event timestamps (`keydown`/`keyup`, depending on implementation)
- derived features:
  - dwell time: key down -> key up
  - flight time: key down/up -> next key down
- normalized rhythm signature

## Why Quantization

Exact millisecond matching is too strict for humans and noisy devices. Bucketization is a simple tolerance mechanism:

- `F` (Fast):    < 120 ms
- `M` (Medium):  120-239 ms
- `S` (Slow):    240-399 ms
- `P` (Pause):   >= 400 ms

The thresholds are illustrative and should be calibrated per device/user.

## Verification Modes

### Deterministic mode (simple PoC)

- Quantize intervals.
- Build a signature string.
- Derive verifier with KDF(base_password + ":" + signature, salt).
- Compare against stored verifier.

Pros: simple, deterministic.
Cons: brittle; small boundary shifts can cause rejection.

### Fuzzy/biometric mode (more realistic)

- Store a reference timing vector/profile.
- Compute similarity distance (Euclidean/cosine/DTW-like approaches).
- Accept if score is within tolerance.

Pros: more tolerant.
Cons: no longer a simple deterministic password hash; requires careful biometric-data handling.

## Duress Mode (Concept)

A "duress rhythm" uses the same visible characters but a distinct timing pattern to trigger an alternate outcome.

Possible outcomes (high-risk, design-dependent):

- open decoy data
- unlock restricted session
- suppress real secrets
- emit silent alert

Risks:

- stress-induced mistyping during real coercion
- accidental activation
- observer may notice unnatural pauses
- legal/ethical/safety implications depending on deployment

For a PoC, duress should be treated as a simulated branch only, not a safety guarantee.

## Recommended Real-World Safeguards

- Argon2id for verifier derivation
- per-user random salts
- constant-time verifier comparison
- rate limiting / backoff
- recovery codes or secondary factor
- explicit enrollment confirmation (multiple consistent samples)
- measurement and calibration phase (FAR/FRR)
- secure storage and privacy controls for behavioral data
