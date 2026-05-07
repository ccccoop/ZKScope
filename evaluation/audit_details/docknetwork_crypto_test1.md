# Privacy Leakage Audit Report: docknetwork_crypto (LegoGroth16 )

## Overview
- Project: `docknetwork_crypto (LegoGroth16 )`
- Circuit: `legogroth16/test-vectors/circuits/test1.circom`
- Circuit: `test1.circom`
- Finding type: Full Leak
- Affected signal(s): x
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
pragma circom 2.0.0;

/* This circuit template checks that y = x^3 + x + 5. */

template Test1  {
    signal input x;
    signal output y;

    signal t1 <== x * x;      // t1 = x²
    signal t2 <== t1 * x;     // t2 = x³
    y <== t2 + x + 5;         // y = x³ + x + 5
}

component main = Test1;
```
```circom
：I(x) = {(x, Full)}

op_id 3  (Mul):   t1 = x * x    → I(t1) = I(x) ⊎ I(x) = {(x, Full)}
op_id 7  (Mul):   t2 = t1 * x   → I(t2) = I(t1) ⊎ I(x) = {(x, Full)}
op_id 10 (AddSub): _  = t2 + x  → I(...) = {(x, Full)} ⊎ {(x, Full)} = {(x, Full)}
op_id 13 (AddSub): y  = ... + 5 → I(y)  = {(x, Full)}
```
```circom
DEBUG: Phase 1 output for sig_id 4  from op_id 3  (type: Mul):    {(0, Full)}
DEBUG: Phase 1 output for sig_id 8  from op_id 7  (type: Mul):    {(0, Full)}
DEBUG: Phase 1 output for sig_id 11 from op_id 10 (type: AddSub): {(0, Full)}
DEBUG: Phase 1 output for sig_id 14 from op_id 13 (type: AddSub): {(0, Full)}
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
