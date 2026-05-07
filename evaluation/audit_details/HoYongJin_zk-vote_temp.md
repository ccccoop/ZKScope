# Privacy Leakage Audit Report: HoYongJin_zk-vote

## Overview
- Project: `HoYongJin_zk-vote`
- Circuit: `server/zkp/build_4_5/VoteCheck_temp.circom`
- Circuit: `VoteCheck.circom`
- Finding type: 1 Full Leak
- Affected signal(s): root_in
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template MerkleProof(depth) {
    signal input leaf;
    signal input root;
    signal input pathElements[depth];
    signal input pathIndices[depth];

}
```
```circom
template VoteProof(depth, numOptions) {
    // Secret: user_secret → Poseidon(1) → leaf → MerkleProof
    // Vote:   vote[i]*(1-vote[i])===0, Σvote[i]===1 (1-hot)
    // Output: vote_index = Σ(vote[i]*i)
    // Nullifier: Poseidon(2)(user_secret, election_id) → nullifier_hash
}
```
```circom
template Main(depth, numOptions) {
    signal input root_in;
    signal output root_out;
    // ...
    root_out <== root_in;
}
component main = Main(4, 5);
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
