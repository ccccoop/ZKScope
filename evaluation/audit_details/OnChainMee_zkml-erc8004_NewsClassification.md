# Privacy Leakage Audit Report: OnChainMee_zkml-erc8004

## Overview
- Project: `OnChainMee_zkml-erc8004`
- Circuit: `news-service/circuits/NewsClassification.circom`
- Finding type: Partial Leak
- Affected signal(s): feature1
- Manual classification: Manual review recorded

## Review Summary
The public boundary reveals a constrained predicate, bit, range, or other derived relation over a private signal. The leak is therefore treated as partial unless the surrounding protocol makes that relation sufficient to reconstruct the secret.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template NewsClassification {

    signal input feature1;
    signal input feature2;
    signal input feature3;


    signal output sentiment;
    signal output confidence;
    signal output featuresHash;
}

component main = NewsClassification;
```
```circom
component isPositive = GreaterThan(32);
isPositive.in[0] <== feature1;
isPositive.in[1] <== 0;

component isNegative = LessThan(32);
isNegative.in[0] <== feature1;
isNegative.in[1] <== 0;

sentiment <== isNegative.out + (1 - isPositive.out - isNegative.out) * 2;
```
```circom
component abs = Abs;
abs.in <== feature1;
absFeature1 <== abs.out;


confidenceScore <== 60 + absFeature1 * 20;


component confCheck = LessThan(8);
confCheck.in[0] <== confidenceScore;
confCheck.in[1] <== 100;

confidence <== confCheck.out * confidenceScore + (1 - confCheck.out) * 100;
```

## Conclusion
This case is kept as audit evidence for the evaluation dataset and should be interpreted together with the generated ZKScope logs.
