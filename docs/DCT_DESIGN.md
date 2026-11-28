# How the Data Contract Template was designed

I used Contracts 01–03 as examples and asked ChatGPT to help turn recurring data-sharing requirements into a form. The points below summarise the design requirements and what went into the template.

- Start with the terms that affect data handling. Contract 01 informed the restrictions on competing use and the protection requirements. Contract 02 informed the processing records, documentation, and controlled platform access. Contract 03 informed access to background materials, confidentiality, and the publication notice and objection process.
- Turn the recurring choices into checkboxes and fields for parties, datasets, permitted purposes, recipients, and deadlines. Include exceptions and cross-references where they affect a rule.
- Keep the agreement readable as a PDF, with numbered clauses, definitions, and administrative sections. Add operational schedules to the longer example to exercise requirements such as transfers, local copies, backups, and incident reporting. Their specific terms are project-authored examples.
- Create a way to generate a separate answer key from the selected terms during runtime, this answer key changes depending on the contract. Record which clauses are relevant and which rules they should produce. Run the normal extraction pipeline on the PDF and use the answer key only to score the output.

See the [DCT Authoring guide](DCT_GUIDE.md) for the options in the form.
