# Architecture

This diagram describes the PoC flow for a timing-aware (rhythm-based) password.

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
```
