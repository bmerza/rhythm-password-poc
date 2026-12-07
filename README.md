# Rhythm Password PoC

A proof-of-concept for a **timing-aware password** (keystroke-dynamics password): the same characters can produce a different authentication result depending on the rhythm (timing) used while typing them.

> **Status:** Educational proof of concept / pseudocode only. Not production-ready authentication software.

## Concept

Traditional passwords depend only on *which* characters are entered. This PoC explores adding a second factor embedded in typing behavior: *how* the characters are entered.

For each password attempt, the system captures keystroke timestamps, extracts inter-key intervals, quantizes them into timing buckets (to tolerate small human jitter), and combines the rhythm signature with the base password before deriving a verifier/hash.

The project also documents an optional **duress mode** concept: the same password typed with a distinct rhythm can trigger an alternate action (for example, opening a decoy vault) instead of the normal unlock path. This is included as a design concept only and carries important safety/usability risks (see [Limitations](#limitations)).

## Architecture

```mermaid
flowchart TD
    U[User types password] --> C[Input Capture]
    C --> C1[Capture key events\nkeydown / keyup timestamps]
    C1 --> F[Timing Feature Extractor]
    F --> F1[Compute dwell times\nCompute flight times\nBuild interval vector]

    F1 --> Q[Quantizer / Normalizer]
    Q --> Q1[Map intervals to buckets\ne.g. F=Fast, M=Medium, S=Slow, P=Pause]
    Q1 --> S[Rhythm Signature Builder]
    S --> S1["signature = bucket_1 | bucket_2 | ... | bucket_n"]

    P[Base Password] --> D[Key Derivation / Verification]
    S1 --> D
    D --> D1["payload = base_password + ':' + rhythm_signature\nKDF = Argon2id / PBKDF2 / HMAC-SHA-256"]

    D1 --> M{Mode}

    M -->|Enrollment| E[Profile Store]
    E --> E1[Store verifier + salt + bucket config\n+ optional reference profile]

    M -->|Verification| V[Verifier]
    E1 -. reference .-> V
    V --> R{Match?}

    R -->|Normal rhythm match| A1[Unlock real secret / session]
    R -->|Duress rhythm match| A2[Optional duress action\ne.g. decoy vault / silent alert]
    R -->|No match| A3[Deny access]

    subgraph Notes
        N1[Timing data is sensitive behavioral data]
        N2[Use constant-time comparison for verifiers]
        N3[Provide recovery path to avoid lockout]
    end
```

## Repository Layout

```text
.
├── README.md
├── LICENSE
├── docs/
│   └── DESIGN-NOTES.md
└── pseudocode/
    ├── enroll.pseudocode
    ├── verify.pseudocode
    └── timing_password.pseudocode
```

## Pseudocode Overview

The pseudocode is intentionally language-agnostic and focuses on the core flow:

- `pseudocode/timing_password.pseudocode` — shared types and helper routines (bucketization, signature building, key derivation).
- `pseudocode/enroll.pseudocode` — enrollment flow that records a timing profile and stores a verifier.
- `pseudocode/verify.pseudocode` — verification flow that compares an attempt against normal/duress profiles.

### Core Idea (Simplified)

```text
base_password = "abcd"
intervals_ms  = [90, 180, 310]        # time between keystrokes
rhythm_sig    = "FMS"                  # Fast / Medium / Slow
payload       = "abcd:FMS"
verifier      = KDF(payload, salt)
```

The same base password with a different rhythm produces a different signature and therefore a different derived verifier:

```text
"abcd" + [350, 95, 140] -> "PFM" -> different verifier
```

## Limitations

This is a PoC concept, not a drop-in replacement for standard authentication.

- **Fragile under exact timing:** Raw millisecond matching is unrealistic. Quantization/tolerance is required.
- **Human variability:** Fatigue, stress, injury, keyboard layout, and device latency can change typing rhythm.
- **Duress risk:** Stress during a real coercion event may prevent reproducing a duress rhythm reliably.
- **False triggers:** A natural pause (distraction/phone call) could accidentally match a duress pattern if designed poorly.
- **Side-channel observation:** An observer may notice unusual pauses even if they cannot see the secret meaning.
- **Input/device jitter:** OS scheduling, wireless keyboards, browser timestamp precision, and accessibility tools affect timing.
- **Recovery required:** Without a recovery mechanism, users can lock themselves out.
- **Not a novelty claim:** Keystroke dynamics and timing-based authentication have prior art; this repo is a simple PoC.

## Security Notes (for a real implementation)

- Use a modern password KDF (e.g., Argon2id) with per-user random salt.
- Store only verifiers, never raw passwords or raw timing secrets.
- Use constant-time comparisons for verifier checks.
- Treat timing profiles as sensitive biometric/behavioral data.
- Add rate limiting, lockout/backoff, and audit logging.
- Provide secure account recovery / fallback MFA.
- Evaluate false accept / false reject rates before any real use.
- Do not rely on browser-side timing precision for high-assurance security decisions.

## How to Use This PoC

This repository contains no runnable authentication service. Use it as a starting point for:

1. Reading the architecture and flow.
2. Adapting the pseudocode to a local experiment.
3. Measuring timing variability on your own device.
4. Designing proper tolerance, recovery, and security controls before any real implementation.

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [`LICENSE`](./LICENSE).
