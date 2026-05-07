# Privacy Leakage Audit Report: namnc_circom-2-arithc

## Overview
- Project: `namnc_circom-2-arithc`
- Circuit: `tests\circuits\integration\prefixOps.circom`
- Finding type: 3 Full Leaks
- Affected signal(s): a, b, c
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
    signal input a;
    signal input b;
    signal input c;

    signal output negateA;
    signal output notA;
    signal output complementA;


    negateA <== -a;
    notA <== !a;
    complementA <== ~a;
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
