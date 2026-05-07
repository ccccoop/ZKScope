# Privacy Leakage Audit Report: Ayalyt_blockchain-Verification-Integration

## Overview
- Project: `Ayalyt_blockchain-Verification-Integration`
- Circuit: `compiler-testing/cases/3/temp1.circom`
- Circuit: `cases/3/temp2.circom`
- Circuit: `temp1.circom`
- Circuit: `temp2.circom`
- Circuit: `cases/3/temp1.circom`
- Finding type: Partial Leak
- Affected signal(s): temp1.circom, temp2.circom, GwgIkpPzK0IC, d3ZS9nNOUMFF, U0H8HM5RAOto, ASjLBk8vHA4s, ASjLBk8vHA4s.B7qYCMRWWt6g[0][0], OgPXMuq0UhNt[1][1][1]
- Manual classification: True Positive

## Review Summary
The public boundary reveals a constrained predicate, bit, range, or other derived relation over a private signal. The leak is therefore treated as partial unless the surrounding protocol makes that relation sufficient to reconstruct the secret.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
signal GwgIkpPzK0IC;
GwgIkpPzK0IC <== (0 * (ASjLBk8vHA4s.B7qYCMRWWt6g[0][0] - OgPXMuq0UhNt[0][0][0])
                  + OgPXMuq0UhNt[0][0][0]);
```
```circom
Other→{(731,Full)} → Select→{(731,Full)} → AddSub→{(731,Full)} → ... →  GwgIkpPzK0IC
```
```circom
GwgIkpPzK0IC <== (0 * (ASjLBk8vHA4s.B7qYCMRWWt6g[0][0] - OgPXMuq0UhNt[0][0][0])
                  + OgPXMuq0UhNt[0][0][0])
                + 21888242871839275222246405745257275088548364400416034343698204186575808495617;
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
