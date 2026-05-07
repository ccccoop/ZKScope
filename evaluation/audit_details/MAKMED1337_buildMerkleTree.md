# Privacy Leakage Audit Report: MAKMED1337_ZKP-circom

## Overview
- Project: `MAKMED1337_ZKP-circom`
- Circuit: `circuits/merkleTree/buildMerkleTree.circom`
- Circuit: `incrementalMerkleTree.circom`
- Circuit: `BuildMerkleTree.circom`
- Finding type: Full Leak
- Affected signal(s): leaves, root, BuildMerkleTree, HashLeftRight, incrementalMerkleTree.circom, h, hashers[i].hash, left
- Manual classification: False Positive

## Review Summary
The reviewed finding was classified as a false positive after manual inspection. The reported dependency does not expose recoverable private information under the circuit semantics captured in the review notes.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template BuildMerkleTree(levels, index) {
    var totalLeaves = 2 ** levels;

    signal input leaves[totalLeaves];
    signal output root;

    var numHashers = totalLeaves - 1;
    component hashers[numHashers];

    for (var i = 0; i < numHashers; i++) {
        hashers[i] = HashLeftRight;
    }


    for (var i = 0; i < numLeafHashers; i++){
        hashers[i].left  <== leaves[i*2];
        hashers[i].right <== leaves[i*2+1];
    }


    for (var i = numLeafHashers; i < numLeafHashers + numIntermediateHashers; i++) {
        hashers[i].left  <== hashers[k*2].hash;
        hashers[i].right <== hashers[k*2+1].hash;
        k++;
    }

    root <== hashers[numHashers - 1].hash;
}

component main = BuildMerkleTree(4, 5);
```
```circom
template HashLeftRight {
    signal input left;
    signal input right;
    signal output hash;
    hash <== Poseidon(2)([left, right]);
}
```
```circom
zkscope:  main component 'BuildMerkleTree' ,：[]

warning: Private Input `leaves` has a FULL LEAK risk mapped to public outputs.
   ┌─ buildMerkleTree.circom:16:5
   │
16 │     signal input leaves[totalLeaves];
   │     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ This private input completely leaks
   │     its exact value via deterministic relation constraints.
   │
   = https://github.com/trailofbits/zkscope/.../ccig-leak.

zkscope: 4 issues found.
```

## Conclusion
This case is kept as a false-positive audit note. It is useful for documenting the boundary of the static approximation and for regression testing future rule refinements.
