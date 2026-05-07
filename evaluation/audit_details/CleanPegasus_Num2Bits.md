# Privacy Leakage Audit Report: CleanPegasus_zero-knowledge-puzzles

## Overview
- Project: `CleanPegasus_zero-knowledge-puzzles`
- Circuit: `CleanPegasus_zero-knowledge-puzzles\Num2Bits\Num2Bits.circom`
- Finding type: 1 Partial Leak
- Affected signal(s): num
- Manual classification: True Positive

## Review Summary
The public boundary reveals a constrained predicate, bit, range, or other derived relation over a private signal. The leak is therefore treated as partial unless the surrounding protocol makes that relation sufficient to reconstruct the secret.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template Num2Bits(n) {
  signal input num;
  signal output out[n];

  var acc = 0;
  var exp = 1;

  for (var i = 0; i<n; i++) {
    out[i] <-- (num >> i) & 1;
    out[i] * (out[i] - 1) === 0;
    acc += out[i] * exp;
    exp = exp + exp;
  }

  acc === num;
}

component main = Num2Bits(4);
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
