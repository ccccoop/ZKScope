# Privacy Leakage Audit Report: OwshenNetwork_bermuda

## Overview
- Project: `OwshenNetwork_bermuda`
- Circuit: `contracts\circuits\coin_withdraw.circom`
- Finding type: Full Leak
- Affected signal(s): user_checkpoint_head, user_latest_values_commitment_head
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
    signal input user_checkpoint_head;
    signal input user_latest_values_commitment_head;

    signal output checkpoint_head;
    signal output latest_values_commitment_head;


    // ...

    checkpoint_head <== user_checkpoint_head;
    latest_values_commitment_head <== user_latest_values_commitment_head;
```
```circom
 component main = CoinWithdraw(2, 2, 1024);
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
