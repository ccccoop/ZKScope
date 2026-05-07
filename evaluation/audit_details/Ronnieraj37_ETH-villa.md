# Privacy Leakage Audit Report: Ronnieraj37_ETH-villa

## Overview
- Project: `Ronnieraj37_ETH-villa`
- Circuit: `Ronnieraj37_ETH-villa\core\circuits\private_swap.circom`
- Finding type: Full Leak
- Affected signal(s): zkscope, out_token_in, out_amount_in
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template PrivateSwap {
    // PRIVATE INPUTS (user provides these, hidden in proof)
    signal input secret;
    signal input token_in;         // Token to sell
    signal input token_out;        // Token to buy
    signal input amount_in;        // Amount to sell
    signal input min_amount_out;   // Minimum to receive

    // PUBLIC OUTPUTS (revealed after proof verification)
    signal output commitment;
    signal output out_token_in;
    signal output out_token_out;
    signal output out_amount_in;
    signal output out_min_amount;




    out_token_in <== token_in;
    out_token_out <== token_out;
    out_amount_in <== amount_in;
    out_min_amount <== min_amount_out;
}
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
