# XFed

Follow the [Gorina5 setup guide](docs/runpipeline.md) to run XFed on the server
and open it in your local browser.

[Here](https://drive.google.com/file/d/10LlHQO3RLFFk9F6UlOmtxFXOxIp8pHSb/view?usp=sharing) is a video demo showcase of the pipeline and project features that I worked on for the duration of this project.

The UI lists installed models. Enable **Parallelize the selected model** to choose
concurrent workers with Auto placement or a different GPU for each worker.
The dashboard supports stages 1.1-1.4 and 2, independent stage runs, output inspection,
cancellation between operations, and cached model requests for retry.
Rerunning a stage invalidates its downstream outputs.

Ollama is used for relevance classification (1.3) and policy creation (2); enrichment (1.4) resolves context deterministically.

Stage 2 extracts atomic rules with source IDs, copies original evidence locally, compiles ODRL internally, then
checks each clause for unsupported rules and omissions with a fresh model request.
One correction is allowed; rejected and partial clauses remain in the generation
report. The check uses the same model.
The model-facing grammar separates modalities, uses a small condition vocabulary,
and lets explicit ONLY restrictions state allowed alternatives; code computes their
forbidden complement. Source checks require explicit deadlines, time spans and
resolved targets. They cover known patterns, not every legal construction.
The saved `policy.json` uses the readable v2 schema: one `rules` list and one
`sources` catalogue, including exact quotations and PDF locations. **Export ODRL**
provides the compatibility representation. Old policy files remain readable.
See [standards alignment](docs/STANDARDS_ALIGNMENT.md) for the field mappings.
Optional OSDU metadata, unresolved parameters/parties, prerequisites and remedies
are preserved. Schema simplification alone does not demonstrate better extraction.
Actor/asset labels must appear in cited source clauses. Unsupported rule groups are
withheld together with their prerequisites; supported groups can remain as an
explicit partial draft.
Policy thinking Auto enables supported Qwen3.5 reasoning; classification Auto stays
off when supported. UI and policy-pilot defaults reserve 12,288 output tokens in a 32,768-token
context. Existing model configuration and explicit run settings take precedence.
Evaluation saves predictions and provisional scores after each completed request;
unfinished cases stay visible until final scoring.
Relevant and uncertain clauses reach generation; classification exclusions are
recorded. Rules with missing issuers use an ODRL Set. Context overflow fails
explicitly. Rerun through policy creation after updating to rebuild extraction
metadata and context.

The [Evaluation guide](docs/evaluation.md) explains the DCT scores and the non-template benchmarks.
Contracts 01–05 remain on disk as research sources and are hidden from the UI. **Policy review**
is a static visual demo with labelled sample content and inert buttons. It has
no node connections, review actions, downloads or amendment logic.

**DCT authoring (Data Contract Template)** creates a contract PDF from selected data-sharing terms.
See the [DCT Authoring guide](docs/DCT_GUIDE.md) for the form and review workflow
and the [DCT design notes](docs/DCT_DESIGN.md) for how the template was developed.
The PDF passes through the same stages 1.1–2. Terms and the frozen reference stay
outside the extraction input and are used only for post-run comparison. Results
appear in the Evaluation tab after selecting the saved contract. They measure
agreement with the supported template, not arbitrary-contract accuracy. Changes
create a new contract revision; editing its PDF/reference invalidates the score.
Optional DCT terms cover AES-256 encryption, storage countries, legally required
disclosure and retention exceptions. The saved JSON supplies the readable policy
and exact clause/PDF-page links shown beside it.
The **Research collaboration preset** adds controlled platform access, processing
records with cross-clause scope, dated Background access and publication notice,
objection and delay windows. Supporting clauses appear beside the extracted rule.
It also covers authorised users, re-identification, attribution, error reporting,
data/documentation delivery and deletion certificates. New agreements freeze
classification labels for every PDF chunk alongside their expected policy rules.
The **30-page evaluation preset** adds operational schedules and 131 expected rules.
Created DCT agreements appear in Contracts and Evaluation automatically.

**Contracts → Reusable clause library** stores local clause–policy cases. Review
the source/context and rules before approving exact reuse. New requirements are
generated; related cases provide retrieved examples for a fresh interpretation;
approved identical clauses and dependencies reuse a revalidated compiled plan.
This MVP uses lexical retrieval, with no extra service or embedding model.
Changed scope, definitions, model or extraction code blocks exact reuse. Fresh
Evaluation runs disable both retrieval and clause reuse; normal runs report reuse
counts. Approval is a reviewer decision, not evidence of legal correctness.
