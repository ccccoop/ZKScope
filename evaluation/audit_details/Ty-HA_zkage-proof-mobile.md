# Privacy Leakage Audit Report: Ty-HA_zkage-proof-mobile

## Overview
- Project: `Ty-HA_zkage-proof-mobile`
- Circuit: `Ty-HA_zkage-proof-mobile\circuits\simple_age_verification.circom`
- Finding type: 2 Full Leaks
- Affected signal(s): userAge, minAge
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template VerySimpleAgeVerification {
    signal input userAge;      // Private: user's actual age
    signal input minAge;       // Public: minimum age required
    signal output minAgeOut;   // Public: echo the minimum age
    signal output ageSquared;  // Public: userAge squared (to prove we know the age)

    // Simple constraints
    minAgeOut <== minAge;
    ageSquared <== userAge * userAge;
```
```circom
    signal diff;
    diff <== userAge - minAge;
    signal validAge;
    validAge <== diff * diff;
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
