# Privacy Leakage Audit Report: CaptainLEVI-XXX_zk2FA

## Overview
- Project: `CaptainLEVI-XXX_zk2FA`
- Circuit: `CaptainLEVI-XXX_zk2FA\circuit\HashCheck\hashCheck.circom`
- Finding type: 1 Full Leak
- Affected signal(s): hash
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template Main {
    signal input pass;
    signal input addr;
    signal input hash;

    signal output out;

    component h = Poseidon(2);
    h.inputs[0] <== addr;
    h.inputs[1] <== pass;
    out <== h.out;
    out === hash;
}
component main = Main;
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
