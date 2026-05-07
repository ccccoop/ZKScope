# Privacy Leakage Audit Report: jose-blockchain_opencircom

## Overview
- Project: `jose-blockchain_opencircom`
- Circuit: `test/circuits/arithmetic_test.circom`
- Finding type: 1 Full Leak
- Affected signal(s): arr3[3]
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template ArithmeticTest {
    signal input arr3[3];        // Private
    signal input a2[2];          // Private
    signal input b2[2];          // Private
    signal output sum3;          // Public: sum arr3[i]
    signal output sum1;          // Public: arr3[0]  (Sum(1))
    signal output inner2;        // Public: a2*b2

    component s3 = Sum(3);       // sum3 = arr3[0]+arr3[1]+arr3[2]
    component s1 = Sum(1);
    component ip2 = InnerProduct(2); // inner2 = a2[0]*b2[0]+a2[1]*b2[1]
    // ...
}
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
