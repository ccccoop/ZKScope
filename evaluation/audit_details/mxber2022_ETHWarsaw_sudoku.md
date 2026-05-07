# Privacy Leakage Audit Report: mxber2022_ETHWarsaw

## Overview
- Project: `mxber2022_ETHWarsaw`
- Circuit: `mxber2022_ETHWarsaw\zksnark\packages\circuit\circuits\sudoku.circom`
- Finding type: 1 Full Leak
- Affected signal(s): b
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template sudoku(n) {
    signal input a;
    signal input b;
    signal output c;

    signal int[n];
    int[0] <== a*a + b;
    for (var i=1; i<n; i++) {
        int[i] <== int[i-1]*int[i-1] + b;
    }
    c <== b;
}
component main = sudoku(1000);
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
