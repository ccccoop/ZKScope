# Privacy Leakage Audit Report: CGuthmann_Infrachain_ZeroKnowledge

## Overview
- Project: `CGuthmann_Infrachain_ZeroKnowledge`
- Circuit: `CGuthmann_Infrachain_ZeroKnowledge\circuits\circuit_rsa_encrypt.circom`
- Finding type: 2 Full Leaks
- Affected signal(s): e, N
- Manual classification: False Positive

## Review Summary
The reviewed finding was classified as a false positive after manual inspection. The reported dependency does not expose recoverable private information under the circuit semantics captured in the review notes.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
component main = rsa_encrypt(250);
```
```circom
    //publishing public key
    signal output e_out <== e;
    signal output N_out <== N;
```
```circom
    signal output c <-- trace[n-1] % N;
```

## Conclusion
This case is kept as a false-positive audit note. It is useful for documenting the boundary of the static approximation and for regression testing future rule refinements.
