# Privacy Leakage Audit Report: busyapedao_zksafebox-contract

## Overview
- Project: `busyapedao_zksafebox-contract`
- Circuit: `busyapedao_zksafebox-contract\zk\main3.circom`
- Finding type: 1 Full Leak
- Affected signal(s): in
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template Main {
    signal input in[3];
    signal output out[4];

    poseidon1.inputs[0] <== in[0];  //psw
    out[0] <== poseidon1.out;

    poseidon2.inputs[0] <== in[0];  //psw
    poseidon2.inputs[1] <== in[1];  //tokenAddr
    poseidon2.inputs[2] <== in[2];  //amount

    out[1] <== in[1];
    out[2] <== in[2];
    out[3] <== poseidon2.out;
}
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
