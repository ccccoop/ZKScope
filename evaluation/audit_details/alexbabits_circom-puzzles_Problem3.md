# Privacy Leakage Audit Report: alexbabits_circom-puzzles

## Overview
- Project: `alexbabits_circom-puzzles`
- Circuit: `alexbabits_circom-puzzles\BonusProblems\Problem3.circom`
- Finding type: 1 Full Leak
- Affected signal(s): in[n]
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template Sort(n, bitSize) {
    signal input in[n];

    signal output advice[n];
    signal output out[n];

    var arr[n];
    // copy in to arr
    for (var i = 0; i < n; i++) {
        arr[i] = in[i];
    }
    // selection sort arr ...

    // copy sorted arr to out
    for (var i = 0; i < n; i++) {
        out[i] <-- arr[i];
        advice[i] <-- advice_[i];
    }
    ForceIsPermutation(n)(in, out, advice);
}
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
