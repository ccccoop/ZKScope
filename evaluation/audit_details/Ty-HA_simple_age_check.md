# Privacy Leakage Audit Report: Ty-HA_simple

## Overview
- Project: `Ty-HA_simple`
- Circuit: `circuits/simple_age_check.circom`
- Finding type: Full Leak
- Affected signal(s): minAge, ageDiff, n
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
pragma circom 2.0.0;

template SimpleAgeCheck {
    signal input userAge;    // Private input - the user's actual age
    signal input minAge;

    signal output result;    // Public output - minAge for verification

    signal ageDiff;
    ageDiff <== userAge - minAge;

    result <== minAge;
}
component main = SimpleAgeCheck;
```
```circom
ageDiff <== userAge - minAge;
```
```circom
component ageCheck = GreaterEqThan(8);
ageCheck.in[0] <== userAge;
ageCheck.in[1] <== minAge;
result <== ageCheck.out;
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
