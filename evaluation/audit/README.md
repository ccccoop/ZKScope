# Privacy Leakage Audit Tracker

This directory records the manual review process for privacy-leakage findings reported by ZKScope. Detailed reports are stored in `evaluation/audit_details/`; raw logs are available under `evaluation/evaluation_logs/<project>/` when present.

## Column Definitions

- Project: GitHub project or benchmark case containing the finding.
- Finding type: Full Leak, Partial Leak, or another reviewed privacy category.
- Manual classification: reviewer decision such as True Positive, False Positive, or resolved by a rule update.
- Affected signals: private signals or derived values discussed in the detailed report.
- Report: link to the detailed audit note.

## Reviewed Cases

| Project | Finding type | Manual classification | Affected signals | Report |
|---|---|---|---|---|
| 0xShiiro_ZK-learnings | 1 Full Leak | True Positive | a | [details](../audit_details/0xShiiro_ZK-learnings_array.md) |
| ABaaaC_zkKaggle | 1 Full Leak | True Positive | in | [details](../audit_details/ABaaaC_zkKaggle_MaxPool2D.md) |
| Alchemist21_pecunia | 1 Full Leak | True Positive | in[3] | [details](../audit_details/Alchemist21_pecunia_main3.md) |
| Ayalyt_blockchain-Verification-Integration | Partial Leak | True Positive | temp1.circom, temp2.circom, GwgIkpPzK0IC, d3ZS9nNOUMFF, U0H8HM5RAOto, ASjLBk8vHA4s, ASjLBk8vHA4s.B7qYCMRWWt6g[0][0], OgPXMuq0UhNt[1][1][1] | [details](../audit_details/Ayalyt_cases3_obfuscation.md) |
| Ayalyt_temp2 | Full/Partial Leak | Manual review recorded | NreLtQRSdp6v[1][1], JPqsdBb7F6FN, Other, BitExtract, Select, NreLtQRSdp6v, a, c | [details](../audit_details/Ayalyt_temp2_FullVsPartial.md) |
| CGuthmann_Infrachain_ZeroKnowledge | 2 Full Leaks | False Positive | e, N | [details](../audit_details/CGuthmann_Infrachain_ZeroKnowledge.md) |
| CGuthmann_Infrachain_ZeroKnowledge | 1 Full Leak | True Positive | totalSum | [details](../audit_details/CGuthmann_Infrachain_ZeroKnowledge_claim.md) |
| CaptainLEVI-XXX_zk2FA | 1 Full Leak | True Positive | hash | [details](../audit_details/CaptainLEVI-XXX_zk2FA.md) |
| CleanPegasus_zero-knowledge-puzzles | Full Leak | False Positive | in | [details](../audit_details/CleanPegasus_IsZero.md) |
| CleanPegasus_zero-knowledge-puzzles | 1 Partial Leak | True Positive | num | [details](../audit_details/CleanPegasus_Num2Bits.md) |
| DebRC_Vortex | 2 Partial Leaks | True Positive | a, b | [details](../audit_details/DebRC_Vortex.md) |
| Galactica-corp_galactica-monorepo | 2 Full Leaks | True Positive | xL_in, xR_in | [details](../audit_details/Galactica-corp_galactica-monorepo.md) |
| Ghostkey316_ghostkey-316-vaultfire-init | 1 Partial Leak | True Positive | entropy, salt | [details](../audit_details/Ghostkey316_ghostkey-316-vaultfire-init.md) |
| HoYongJin_zk-vote | 1 Full Leak | False Positive | root_in | [details](../audit_details/HoYongJin_zk-vote.md) |
| HoYongJin_zk-vote | 1 Full Leak | True Positive | root_in | [details](../audit_details/HoYongJin_zk-vote_temp.md) |
| Kartikvyas1604_TrustNet | 1 Full Leak | True Positive | employeeSecret | [details](../audit_details/Kartikvyas1604_TrustNet.md) |
| Lightency-io_GreenTrust | 1 Full Leak + 1 Partial Leak | True Positive | a, b | [details](../audit_details/Lightency-io_GreenTrust.md) |
| MAKMED1337_ZKP-circom | Full Leak | False Positive | leaves, root, BuildMerkleTree, HashLeftRight, incrementalMerkleTree.circom, h, hashers[i].hash, left | [details](../audit_details/MAKMED1337_buildMerkleTree.md) |
| OnChainMee_zkml-erc8004 | Partial Leak | Manual review recorded | feature1 | [details](../audit_details/OnChainMee_zkml-erc8004_NewsClassification.md) |
| OwshenNetwork_bermuda | Full Leak | True Positive | user_checkpoint_head, user_latest_values_commitment_head | [details](../audit_details/OwshenNetwork_bermuda.md) |
| Pecunia-Labs_pecunia-tron | 1 Full Leak | True Positive | in[1], in[2] | [details](../audit_details/Pecunia-Labs_pecunia-tron.md) |
| Pecunia-Labs_pecunia-tron | 1 Full Leak | True Positive | in[1] | [details](../audit_details/Pecunia-Labs_pecunia-tron_circuit.md) |
| RippnerLabs_cloak-minster-ballot | 1 Full Leak | True Positive | spent_root | [details](../audit_details/RippnerLabs_cloak-minster-ballot.md) |
| Ronnieraj37_ETH-villa | Full Leak | True Positive | zkscope, out_token_in, out_amount_in | [details](../audit_details/Ronnieraj37_ETH-villa.md) |
| Sayhighz_zero-id | 1 Full Leak | True Positive | idDigits[13] | [details](../audit_details/Sayhighz_zero-id.md) |
| Sindri-Labs_sindri-resources | 1 Full Leak | False Positive | hash[32] | [details](../audit_details/Sindri-Labs_sindri-resources_sha256.md) |
| Teycir_ZkPatternFuzz | Full Leak | True Positive | Teycir_ZkPatternFuzz, a, b, sum, rhs, zkscope | [details](../audit_details/Teycir_ZkPatternFuzz.md) |
| Teycir_ZkPatternFuzz | 2 Full Leaks | True Positive | nullifierIn, amount | [details](../audit_details/Teycir_ZkPatternFuzz_clean_withdraw.md) |
| Ty-HA_simple | Full Leak | True Positive | minAge, ageDiff, n | [details](../audit_details/Ty-HA_simple_age_check.md) |
| Ty-HA_zkage-proof-mobile | 2 Full Leaks | True Positive | userAge, minAge | [details](../audit_details/Ty-HA_zkage-proof-mobile.md) |
| Ty-HA_zkage-proof-mobile | 2 Full Leaks | True Positive | userAge, minAge | [details](../audit_details/Ty-HA_zkage-proof-mobile_test.md) |
| agnij-dutta_sigil | 1 Full Leak | True Positive | yearsOfLeadership | [details](../audit_details/agnij-dutta_sigil_leadership.md) |
| alexbabits_circom-puzzles | 1 Full Leak | True Positive | in[n] | [details](../audit_details/alexbabits_circom-puzzles_Problem3.md) |
| beto-rocha-blockchain_EnerTradeZK | 1 Full Leak | True Positive | a | [details](../audit_details/beto-rocha-blockchain_EnerTradeZK.md) |
| busyapedao_zksafebox-contract | 1 Full Leak | True Positive | in | [details](../audit_details/busyapedao_zksafebox-contract.md) |
| costa-group_circom_tests | Full Leak | False Positive | correct_1, correct_9, correct_2, x, in, correct_3, correct_5, n | [details](../audit_details/costa-group_circom_tests_branch.md) |
| costa-group_circom_tests | Full Leak | True Positive | A, a.in1, a.in2, known_last_assignment_1_signal_comp, C, in, B, known_last_assignment_1_mixed | [details](../audit_details/costa-group_detecting_last.md) |
| danielfsha_Card-RPG | 1 Full Leak | True Positive | shuffled_deck[52] | [details](../audit_details/danielfsha_Card-RPG.md) |
| darklakefi_darklake-monorepo | 1 Full Leak | True Positive | privateAmount | [details](../audit_details/darklakefi_darklake-monorepo_swap4.md) |
| docknetwork_crypto (LegoGroth16 ) | Full Leak | True Positive | x | [details](../audit_details/docknetwork_crypto_test1.md) |
| elohcrypto_zk-hybrid-rollup | 1 Full Leak | False Positive | batchId | [details](../audit_details/elohcrypto_zk-hybrid-rollup.md) |
| harshit6239_ZK-Crowdfunding-Audit | 2 Full Leaks | True Positive | total, commitments | [details](../audit_details/harshit6239_ZK-Crowdfunding-Audit.md) |
| hshadab_agentkit | 3 Full Leaks | True Positive | decision, confidence, proofHash | [details](../audit_details/hshadab_agentkit_option_b.md) |
| hshadab_agentkit | 5 Full Leaks | True Positive | decision, confidence, proofHash, modelHash, policyHash | [details](../audit_details/hshadab_agentkit_option_b_v2.md) |
| huyphamcs_oyrade-contract-privacy | Full Leak | True Positive | withdraw.circom, amount, noteNullifier, noteAssetId, deposit1.circom, combine1to2.circom, inNullifier, nullifier | [details](../audit_details/huyphamcs_oyrade-contract-privacy_full.md) |
| huyphamcs_oyrade-contract-privacy | 2 Full Leaks | True Positive | in1Nullifier, in2Nullifier | [details](../audit_details/huyphamcs_oyrade-contract-privacy_merge2to2.md) |
| jose-blockchain_opencircom | 1 Full Leak | True Positive | arr3[3] | [details](../audit_details/jose-blockchain_opencircom_arithmetic.md) |
| jose-blockchain_opencircom | 2 Full Leaks | True Positive | q, r | [details](../audit_details/jose-blockchain_opencircom_divrem.md) |
| mihirsinghal_double-blind-something | 1 Full Leak | True Positive | validHashes | [details](../audit_details/mihirsinghal_double-blind-something.md) |
| misc_timeReward | 1 Full Leak | True Positive | newStateCommitment, MIN_CLAIM_INTERVAL, BASE_REWARD_RATE, MAX_CLAIM_INTERVAL, x, HighGasCircuit | [details](../audit_details/misc_timeReward_vortex1.md) |
| mxber2022_ETHWarsaw | 2 | True Positive | nullifier | [details](../audit_details/mxber2022_ETHWarsaw.md) |
| mxber2022_ETHWarsaw | 1 Full Leak | True Positive | b | [details](../audit_details/mxber2022_ETHWarsaw_sudoku.md) |
| namnc_circom-2-arithc | 1 Partial Leak | True Positive |  | [details](../audit_details/namnc_circom-2-arithc_infixOps.md) |
| namnc_circom-2-arithc | 3 Full Leaks | True Positive | a, b, c | [details](../audit_details/namnc_circom-2-arithc_prefixOps.md) |
| namnc_xEqX | Full Leak | False Positive | x, out, xEqX.circom, addZero.circom, mainTemplateArgument.circom | [details](../audit_details/namnc_xEqX.md) |
| ngmachado_stealth-payment-cli | 1 Full Leak | True Positive | commitment | [details](../audit_details/ngmachado_stealth-payment-cli.md) |
| saharAP_phd-nova-zkml | 1 Full Leak | True Positive | argmax_out | [details](../audit_details/saharAP_phd-nova-zkml.md) |
| santacroce-tech_zkgame | Full Leak | False Positive | movement.circom, timestamp, timeCraft.circom, newStateCommitment, playerId, inventory[64], currency, ownedStores[10] | [details](../audit_details/santacroce-tech_zkgame.md) |
| socathie_circomlib-ml | 1 Full Leak | False Positive | argmax_out | [details](../audit_details/socathie_circomlib-ml_mnist.md) |
| victoirefem_bp_final | Full Leak | False Positive | victoirefem_bp_final, x0, x5, x3, zkscope, leq_3_3, Other, FK | [details](../audit_details/victoirefem_bp_final.md) |
