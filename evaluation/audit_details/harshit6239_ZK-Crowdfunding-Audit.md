# Privacy Leakage Audit Report: harshit6239_ZK-Crowdfunding-Audit

## Overview
- Project: `harshit6239_ZK-Crowdfunding-Audit`
- Circuit: `harshit6239_ZK-Crowdfunding-Audit\circuits\crowdfund_commit.circom`
- Finding type: 2 Full Leaks
- Affected signal(s): total, commitments
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
    // PUBLIC INPUTS
    signal input total;
    signal input commitments[n];

    // PUBLIC OUTPUTS
    signal output total_out;
    signal output commitments_out[n];

    // ...
    for (var i = 0; i < n; i++) {
        commitments_out[i] <== commitments[i];
    }
    total_out <== total;

// Instantiate main circuit with 4 donors
component main = CrowdfundWithCommitments(4);
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
