# Privacy Leakage Audit Report: saharAP_phd-nova-zkml

## Overview
- Project: `saharAP_phd-nova-zkml`
- Circuit: `saharAP_phd-nova-zkml\sonobe_scheme\circuits\conv2_test.circom`
- Finding type: 1 Full Leak
- Affected signal(s): argmax_out
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
    signal input argmax_out;
    signal output out;
    argmax.out <== argmax_out;
    out <== argmax.out;
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
