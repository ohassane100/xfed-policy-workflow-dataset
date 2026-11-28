# Evaluation

## DCT agreements in the dashboard

Create an agreement in DCT Authoring, then select it in the **Evaluation** tab.
Stages 1.1–2 process the PDF. The form's selected terms and generated answer key
stay outside the model input. Evaluation disables clause reuse and retrieval.

Stage 1.3 reports accuracy and macro precision, recall, and F1 over the classes
present in the answer key. Stage 2 compares complete rules by source clause and
reports missing, extra, or mismatched rules, routing, and behaviour checks such
as deadline and exception tests. These scores measure agreement with the
DCT-generated reference for that PDF. The answer key has no independent expert
review. Editing the PDF or reference invalidates the saved comparison.

## Existing contracts

The classification benchmark uses a provisional reference with 300 development
chunks from Contracts 01–03 and all 76 chunks from Contract 05. It supplies frozen
context directly to the classifier. Contract 05 was inspected during development,
and has no expected `NEEDS_CONTEXT` examples.

```powershell
python -m xfed.evaluation describe
python -m xfed.evaluation run --split dev --model qwen3.5:122b-a10b --base-url http://127.0.0.1:11435 --output tmp/classification-dev.json
python -m xfed.evaluation run --model qwen3.5:122b-a10b --base-url http://127.0.0.1:11435 --output tmp/classification-test.json
```

The policy pilot uses a provisional ChatGPT/Codex reference. It scores 10 of 12
selected clauses from Contracts 01–03. It evaluates the rules from each supplied
clause and its frozen context. The logical-rule score recognises supported
representations of equivalent conditions. The reference has no independent
expert review. Failed or missing predictions count in the final denominators.

```powershell
python -m xfed.policy_evaluation describe
python -m xfed.policy_evaluation run --workers 3 --output tmp/policy-pilot.json
python -m xfed.policy_evaluation score --predictions tmp/policy-pilot.json --output tmp/policy-pilot-scores.json
```

Use `--reference evaluation/policy_validation.json` to run the additional eight
clause cases. Keep those results separate from the original pilot.

## Files in `evaluation/`

| File | Purpose |
| --- | --- |
| [`reference.json`](../evaluation/reference.json) | Frozen labels for the existing-contract classification benchmark. |
| [`policy_reference.json`](../evaluation/policy_reference.json) | Expected rules for the existing-contract policy pilot. |
| [`policy_validation.json`](../evaluation/policy_validation.json) | Optional additional policy cases for checking extraction changes. |
| `cases.json` | Local reusable clause library, including human approvals. Git ignores it. |
| `runs/` | Local dashboard benchmark reports. Git ignores this directory. |

DCT references and results are saved beside each generated agreement under
`contracts/dct_*/`.
