# Privacy Leakage Audit Report: Lightency-io_GreenTrust

## Overview
- Project: `Lightency-io_GreenTrust`
- Circuit: `Lightency-io_GreenTrust\ZKP\equal.circom`
- Finding type: 1 Full Leak + 1 Partial Leak
- Affected signal(s): a, b
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template EqualCheck {
    signal input a;
    signal input b;
    signal output result;
    signal output publicA;

    component isEqual = IsEqual;
    isEqual.in[0] <== a;
    isEqual.in[1] <== b;

    result <== isEqual.out;
    publicA <== a;
}
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
