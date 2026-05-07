# Privacy Leakage Audit Report: elohcrypto_zk-hybrid-rollup

## Overview
- Project: `elohcrypto_zk-hybrid-rollup`
- Circuit: `elohcrypto_zk-hybrid-rollup\circuits\batch.circom`
- Finding type: 1 Full Leak
- Affected signal(s): batchId
- Manual classification: False Positive

## Review Summary
The reviewed finding was classified as a false positive after manual inspection. The reported dependency does not expose recoverable private information under the circuit semantics captured in the review notes.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
    signal input batchId; // Batch identifier
    signal output publicBatchId; // Public batch identifier
    publicBatchId <== batchId; // Expose batchId as public signal
```

## Conclusion
This case is kept as a false-positive audit note. It is useful for documenting the boundary of the static approximation and for regression testing future rule refinements.
