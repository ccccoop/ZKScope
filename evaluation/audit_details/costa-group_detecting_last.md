# Privacy Leakage Audit Report: costa-group_circom_tests

## Overview
- Project: `costa-group_circom_tests`
- Circuit: see the corresponding evaluation log for the exact source path.
- Finding type: Full Leak
- Affected signal(s): A, a.in1, a.in2, known_last_assignment_1_signal_comp, C, in, B, known_last_assignment_1_mixed
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template C {
    signal input in;
    signal output out;
    out <== in * in;          // C: out = in²
}

template B / B(n) {
    signal input in1 [, in2];
    signal output out;
    out <== in1 * in2;        // B: out = in1 × in2
}
```
```circom
template A {
    signal input in;
    signal output out;
    component a = B;
    component a1 = C;
    a1.in <== in;
    a.in1 <== a1.out;
    a.in2 <== a1.out;
    out <== a.out;       // = in² × in² = in⁴
}
```
```circom
template A {
    signal input in;
    signal output out;
    component a = B;     // B: out = in1 × in2[1]
    component a1 = C;
    var mivar = in;
    a1.in <== in;
    a.in1 <== a1.out;      // in²
    a.in2[1] <== mivar;
    a.in2[0] <== a1.out;
    out <== a.out;         // = in² × in = in³
}
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
