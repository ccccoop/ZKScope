# Privacy Leakage Audit Report: huyphamcs_oyrade-contract-privacy

## Overview
- Project: `huyphamcs_oyrade-contract-privacy`
- Circuit: `huyphamcs_oyrade-contract-privacy\zk\circuits\merge2to2.circom`
- Circuit: `withdraw.circom`
- Finding type: 2 Full Leaks
- Affected signal(s): in1Nullifier, in2Nullifier
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template Merge2To2(depth) {
    // PUBLIC OUTPUTS
    signal output n1;
    signal output n2;

    // PRIVATE INPUT NOTE 1 (spent)
    signal input in1Nullifier;

    // PRIVATE INPUT NOTE 2 (spent)
    signal input in2Nullifier;



    // --- Output nullifiers ---
    n1 <== in1Nullifier;
    n2 <== in2Nullifier;
}
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
