# Privacy Leakage Audit Report: Kartikvyas1604_TrustNet

## Overview
- Project: `Kartikvyas1604_TrustNet`
- Circuit: `Kartikvyas1604_TrustNet\circuits\transaction_membership.circom`
- Finding type: 1 Full Leak
- Affected signal(s): employeeSecret
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template TransactionMembership {
    // Private inputs
    signal input employeeSecret;
    signal input pathElements[20];
    signal input pathIndices[20];

    // Public inputs
    signal input merkleRoot;
    signal output nullifier;

    // Simplified leaf computation (replace with Poseidon in production)
    signal leaf;
    leaf <== employeeSecret * employeeSecret;


    signal computedHash[21];
    computedHash[0] <== leaf;
    for (var i = 0; i < 20; i++) {
        computedHash[i+1] <== computedHash[i] + pathElements[i];
    }

    // Verify root matches
    rootCheck <== computedHash[20] - merkleRoot;
    rootCheck === 0;


    nullifier <== employeeSecret * 2;
}

component main = TransactionMembership;
```
```circom
nullifier = employeeSecret * 2
    ↓  (,)
employeeSecret = nullifier / 2
```
```circom
Phase 1 output for sig_id 7  from op_id 6  (type: Mul): {(0, Full)}   ← leaf = secret²
Phase 1 output for sig_id 33 from op_id 32 (type: AddSub): {(3, Full)} ← computedHash[20]
Phase 1 output for sig_id 39 from op_id 38 (type: Mul): {(0, Full)}   ← nullifier = 2*secret
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
