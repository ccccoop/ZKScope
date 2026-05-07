# Privacy Leakage Audit Report: socathie_circomlib-ml

## Overview
- Project: `socathie_circomlib-ml`
- Circuit: `test/circuits/mnist_test.circom`
- Circuit: `model1_test.circom`
- Finding type: 1 Full Leak
- Affected signal(s): argmax_out
- Manual classification: False Positive

## Review Summary
The reviewed finding was classified as a false positive after manual inspection. The reported dependency does not expose recoverable private information under the circuit semantics captured in the review notes.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
in[28][28][1]  →  Conv2D(3×3, 1→4)  →  BatchNorm2D  →  ReLU  →  AvgPool2D(2×2)
             →  Conv2D(3×3, 4→8)  →  BatchNorm2D  →  ReLU  →  AvgPool2D(2×2)
             →  Flatten2D(5×5×8=200)  →  Dense(200→10)  →  ArgMax(10)  →  out
```
```circom
DEBUG: Phase 1 output for sig_id 161 from op_id 160 (type: Mul): {}
DEBUG: Phase 1 output for sig_id 317 from op_id 316 (type: Mul): {}
... (120+  {})
```
```circom
signal input argmax_out;
signal output out;
// ...
argmax.out <== argmax_out;
out <== argmax.out;
```

## Conclusion
This case is kept as a false-positive audit note. It is useful for documenting the boundary of the static approximation and for regression testing future rule refinements.
