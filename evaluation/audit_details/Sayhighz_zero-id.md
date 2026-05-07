# Privacy Leakage Audit Report: Sayhighz_zero-id

## Overview
- Project: `Sayhighz_zero-id`
- Circuit: `Sayhighz_zero-id\circuits\thai_citizen.circom`
- Finding type: 1 Full Leak
- Affected signal(s): idDigits[13]
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
    sum[0] <== idDigits[0] * 13;
    for (var i = 1; i < 12; i++) {
        sum[i] <== sum[i-1] + idDigits[i] * (13 - i);
    }
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
