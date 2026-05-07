# Privacy Leakage Audit Report: Sindri-Labs_sindri-resources

## Overview
- Project: `Sindri-Labs_sindri-resources`
- Circuit: `Sindri-Labs_sindri-resources\circuit_database\circom\sha256\circuit.circom`
- Finding type: 1 Full Leak
- Affected signal(s): hash[32]
- Manual classification: False Positive

## Review Summary
The reviewed finding was classified as a false positive after manual inspection. The reported dependency does not expose recoverable private information under the circuit semantics captured in the review notes.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template Main(N) {
    signal input in[N];
    signal input hash[32];
    signal output out[32];

    component sha256 = Sha256Bytes(N);
    sha256.in <== in;
    out <== sha256.out;        // out = SHA256(in)

    for (var i = 0; i < 32; i++) {
        out[i] === hash[i];
    }
}

// render this file before compilation
component main = Main(256);
```
```circom
out[i] <== sha256.out[i]          (out  signal output)
out[i] === hash[i]                 (：out[i]  hash[i] )
    ↓
∀i: hash[i] = out[i] = SHA256(in)[i]   
```
```circom
： x, SHA256(x) = h
- h：, →  public input
- x  ：, →  private input
```

## Conclusion
This case is kept as a false-positive audit note. It is useful for documenting the boundary of the static approximation and for regression testing future rule refinements.
