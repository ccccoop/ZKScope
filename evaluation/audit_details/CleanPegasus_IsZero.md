# Privacy Leakage Audit Report: CleanPegasus_zero-knowledge-puzzles

## Overview
- Project: `CleanPegasus_zero-knowledge-puzzles`
- Circuit: `IsZero/IsZero.circom`
- Circuit: `IsZero.circom`
- Circuit: `Num2Bits.circom`
- Circuit: `StatefulComputation.circom`
- Finding type: Full Leak
- Affected signal(s): in
- Manual classification: False Positive

## Review Summary
The reviewed finding was classified as a false positive after manual inspection. The reported dependency does not expose recoverable private information under the circuit semantics captured in the review notes.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
pragma circom 2.1.6;

// If input is 0 return 1, else return 0

template IsZero {
  signal input in;
  signal output out;

  signal inv;
  inv <-- in == 0 ? 1 : 1/in;
  out <== 1 - in * inv;

  in * out === 0;
}

component main = IsZero;
```
```circom
：I(in) = {(in, Full)}

op_id 5  (Other):  inv  = in == 0 ? 1 : 1/in  → I(inv) = {(in, Full)}
op_id 9  (Mul):    t    = in * inv             → I(t)   = I(in) ⊎ I(inv) = {(in, Full)}
op_id 3  (Select): inv  = ternary(...)         → I(inv) = {(in, Full)}    [ternary select]
op_id 14 (Mul):    t'   = in * out             → I(t')  = {(in, Full)}    [for in*out===0]
op_id 16 (AddSub): out  = 1 - in*inv           → I(out) = {(in, Full)}
op_id 19 (Mul):    t''  = in * out             → I(t'') = {(in, Full)}
```
```circom
DEBUG: Phase 1 output for sig_id 6  from op_id 5  (type: Other):   {(0, Full)}
DEBUG: Phase 1 output for sig_id 10 from op_id 9  (type: Mul):     {(0, Full)}
DEBUG: Phase 1 output for sig_id 11 from op_id 3  (type: Select):  {(0, Full)}
DEBUG: Phase 1 output for sig_id 15 from op_id 14 (type: Mul):     {(0, Full)}
DEBUG: Phase 1 output for sig_id 17 from op_id 16 (type: AddSub):  {(0, Full)}
DEBUG: Phase 1 output for sig_id 20 from op_id 19 (type: Mul):     {(0, Full)}
```

## Conclusion
This case is kept as a false-positive audit note. It is useful for documenting the boundary of the static approximation and for regression testing future rule refinements.
