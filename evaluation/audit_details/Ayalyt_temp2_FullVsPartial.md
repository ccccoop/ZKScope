# Privacy Leakage Audit Report: Ayalyt_temp2

## Overview
- Project: `Ayalyt_temp2`
- Circuit: `compiler-testing/workspace/temp/2/temp1.circom`
- Circuit: `compiler-testing/workspace/temp/2/temp2.circom`
- Finding type: Full/Partial Leak
- Affected signal(s): NreLtQRSdp6v[1][1], JPqsdBb7F6FN, Other, BitExtract, Select, NreLtQRSdp6v, a, c
- Manual classification: Manual review recorded

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
template JPqsdBb7F6FN(XihmtdRlNw6Y, nnvCibgpjUEw, MFIlehw5Jb35) {



    signal input NreLtQRSdp6v[1][1];
    signal input opUwiNT3UHOk[1][1];
    signal input m3O9LlqOfPBo[1];
    signal input blZiy4Sg700g[1];


    signal YminHZTvfo2q;
    signal xFxmnHexM0uu[1];
    signal kxDc5REDgNh4[1];
    signal QjU6CeqZkP6h[1][1];

    var XAwGR4tUEkhJ = 7;



}
```
```circom
Phase 1 ：
sig_id 195 (Other):   {(193, Full)}    ← NreLtQRSdp6v
sig_id 196 (Other):   {(1, Full)}      ←
sig_id 206 (AddSub):  {(193, Full), (204, Full)}  ←
sig_id 208 (AddSub):  {(204, Full), (193, Full), (20, Full)}  ←
sig_id 212 (AddSub):  {(204, Full), (210, Full)}  ←
```
```circom
Phase 1 ( Partial)：
sig_id 23 (BitExtract):  {(20, Partial)}  ← NreLtQRSdp6v
... ( Partial )
```

## Conclusion
This case is kept as audit evidence for the evaluation dataset and should be interpreted together with the generated ZKScope logs.
