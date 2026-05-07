# Privacy Leakage Audit Report: costa-group_circom_tests

## Overview
- Project: `costa-group_circom_tests`
- Circuit: see the corresponding evaluation log for the exact source path.
- Finding type: Full Leak
- Affected signal(s): correct_1, correct_9, correct_2, x, in, correct_3, correct_5, n
- Manual classification: False Positive

## Review Summary
The reviewed finding was classified as a false positive after manual inspection. The reported dependency does not expose recoverable private information under the circuit semantics captured in the review notes.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template Prueba(n) {
    signal input in;
    signal output out;
    var x = 0;

    if (n > 5) { x = 1; }

    if (x == 1) {
        out <== in;
    } else {
        out <== 0;
    }
}
component main = Prueba(7);
```
```circom
if (in > 5) { x = 1; }
if (y == 1) { ... }
```
```circom
if (y == 1) {
    out <== in * in;
} else {
    out <== in * in;
}
```

## Conclusion
This case is kept as a false-positive audit note. It is useful for documenting the boundary of the static approximation and for regression testing future rule refinements.
