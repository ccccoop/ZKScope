# Privacy Leakage Audit Report: Teycir_ZkPatternFuzz

## Overview
- Project: `Teycir_ZkPatternFuzz`
- Circuit: `Teycir_ZkPatternFuzz\tests\ground_truth\chains\clean_deposit_withdraw\clean_withdraw.circom`
- Finding type: 2 Full Leaks
- Affected signal(s): nullifierIn, amount
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template CleanWithdraw {
    signal input secret;
    signal input amount;
    signal input nullifierIn;
    signal input root;

    signal output nullifierOut;
    signal output newRoot;
    signal output amountOut;

    nullifierOut <== nullifierIn;

    amountOut <== amount;
}
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
