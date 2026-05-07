# Privacy Leakage Audit Report: Galactica-corp_galactica-monorepo

## Overview
- Project: `Galactica-corp_galactica-monorepo`
- Circuit: `Galactica-corp_galactica-monorepo\packages\zk-certificates\circuits\mains\mimcEnDecrypt.main.circom`
- Finding type: 2 Full Leaks
- Affected signal(s): xL_in, xR_in
- Manual classification: True Positive

## Review Summary
The circuit propagates a private input, or a value algebraically equivalent to that input, to a public output or public-facing equality constraint. Under the reviewed privacy model this makes the private value recoverable from public proof data.

ZKScope was used to trace how private circuit values reach public outputs, public inputs, or constraints that are visible to the verifier. The manual review checks whether the reported dependency is intended public data, an actual private-to-public disclosure, or an artifact of conservative static analysis.

## Relevant Snippet
```circom
	component encrypt = MiMCFeistelEncrypt(220);
	component decrypt = MiMCFeistelDecrypt(220);

	encrypt.xL_in <== xL_in;
	encrypt.xR_in <== xR_in;
	encrypt.k <== k;

	decrypt.xL_in <== encrypt.xL_out;
	decrypt.xR_in <== encrypt.xR_out;
	decrypt.k <== k_two;

	decrypt.xL_out ==> xL_out;
	decrypt.xR_out ==> xR_out;
```

## Conclusion
This case is kept as a true positive for the paper evaluation. The public circuit interface leaks information that the source code treats as private, or omits the Circom public-input declaration that would make the value intentionally public.
