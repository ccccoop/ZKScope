# Privacy Leakage Audit Report: RippnerLabs_cloak-minster-ballot

## Overview
- Project: `RippnerLabs_cloak-minster-ballot`
- Circuit: `RippnerLabs_cloak-minster-ballot\circom\vote\vote.circom`
- Finding type: 1 Full Leak
- Affected signal(s): spent_root
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
    signal input spent_root;



    spent_tree.curr_root <== spent_root;
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
