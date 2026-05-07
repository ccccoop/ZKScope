# Privacy Leakage Audit Report: Ty-HA_zkage-proof-mobile

## Overview
- Project: `Ty-HA_zkage-proof-mobile`
- Circuit: `Ty-HA_zkage-proof-mobile\circuits\test_age_verification.circom`
- Finding type: 2 Full Leaks
- Affected signal(s): userAge, minAge
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template TestAgeVerification {
    signal input userAge;      // Private: user's actual age
    signal input minAge;       // Public: minimum age required
    signal output out1;        // Public: first output
    signal output out2;        // Public: second output

    // Very simple logic for testing
    out1 <== minAge;           // First public signal = minAge
    out2 <== userAge;          // Second public signal = userAge
    // ...
}
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
