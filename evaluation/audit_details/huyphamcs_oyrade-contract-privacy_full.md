# Privacy Leakage Audit Report: huyphamcs_oyrade-contract-privacy

## Overview
- Project: `huyphamcs_oyrade-contract-privacy`
- Circuit: `withdraw.circom`
- Circuit: `deposit1.circom`
- Circuit: `combine1to2.circom`
- Finding type: Full Leak
- Affected signal(s): withdraw.circom, amount, noteNullifier, noteAssetId, deposit1.circom, combine1to2.circom, inNullifier, nullifier
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template Withdraw(depth) {
    signal output amount32;    // PUBLIC
    signal output assetId;     // PUBLIC
    signal output nullifier;   // PUBLIC
    signal output root;        // PUBLIC

    signal input amount;       // PRIVATE
    signal input noteNullifier;// PRIVATE
    signal input noteAssetId;  // PRIVATE



    amount32 <== amount;
    assetId <== noteAssetId;
    nullifier <== noteNullifier;
}
```
```circom
    leaf1 <== poseidon3.out;
    amount32 <== amount;
```
```circom
    leaf1 <== hOut1.out;
    leaf2 <== hOut2.out;
    n1 <== inNullifier;
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
