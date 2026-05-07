# Privacy Leakage Audit Report: Ghostkey316_ghostkey-316-vaultfire-init

## Overview
- Project: `Ghostkey316_ghostkey-316-vaultfire-init`
- Circuit: `quantum_expansion_v2\biolock.circom`
- Finding type: 1 Partial Leak
- Affected signal(s): entropy, salt
- Manual classification: True Positive

## Review Summary
The public boundary reveals a constrained predicate, bit, range, or other derived relation over a private signal. The leak is therefore treated as partial unless the surrounding protocol makes that relation sufficient to reconstruct the secret.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
    signal input entropy;         // Hash of biometric entropy
    signal input salt;            // Optional salt to protect privacy
    signal output uniquenessFlag; // 1 when entropy is non-zero
    signal output saltedEntropy;  // salted entropy for downstream proof composition
```
```circom
    uniquenessFlag <== entropy != 0;
    saltedEntropy <== entropy + salt;
```
```circom
    in * out === 0;
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
