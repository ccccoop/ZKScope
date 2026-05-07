# Privacy Leakage Audit Report: agnij-dutta_sigil

## Overview
- Project: `agnij-dutta_sigil`
- Circuit: `agnij-dutta_sigil\web3\circuits\credentials\leadership_credential.circom`
- Finding type: 1 Full Leak
- Affected signal(s): yearsOfLeadership
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
