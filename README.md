# Guideline, Compared

Free, no-login pages that put major clinical guidelines side by side on
questions where they genuinely disagree — with links to every source, an
explicit statement of *what kind* of disagreement it is, and no
recommendations of any kind.

Design rules (load-bearing, not aspirational):

1. **AI at ingestion time only.** Nothing AI-generated reaches a reader.
   Every claim passes a human review gate (`reviewed_by_human`) before the
   DRAFT badge comes off.
2. **The tool never advises.** It shows what each body says and links out.
3. **Every question must be answerable by every body in the same frame**
   (schema rule) — otherwise the page manufactures fake disagreement.
4. **`disagreement_type` is the product.** Factual vs evidence-threshold vs
   values-tradeoff vs resource-context: knowing which one you're looking at
   changes how you talk to your own clinician.
5. **Time-sensitivity is explicit.** Pending trials that could flip a stance
   are on the page (`evidence_pending`), with the date we last checked.

## Structure

- `index.html` — GBS prevention page (self-contained; question data embedded
  as JSON in a `<script type="application/json">` block for machines)
- `data/` — one JSON file per question (schema v0.2)
- `schema/question.schema.json` — the contract, with the design decisions
  documented inline

## Publishing checklist (per page)

- [ ] Verify every claim against the linked source documents
- [ ] Check `evidence_pending` trial status (GBS3: ISRCTN49639731)
- [ ] Flip `reviewed_by_human` to `true` in the data JSON *and* the embedded copy
- [ ] Remove the DRAFT badge in `index.html`
- [ ] Update `last_verified`
