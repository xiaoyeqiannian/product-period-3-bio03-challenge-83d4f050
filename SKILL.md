---
name: traceable-biological-pathway-figures
version: 0.1.0
description: Build or edit source-traceable biological mechanism and pathway diagrams from the supplied case materials, with explicit interaction semantics, editable vector sources, real PNG/PDF exports, and auditable result records. Use for pathway diagrams, cellular mechanisms, signaling cascades, and source-preserving biological figure edits.
---

# Traceable biological pathway figures

## Start with the actual case

Read `/input/case.json`, `/input/task.md`, every supplied paper, figure, table, data file, editable source, and `artifacts/figure-workorder.json` when present. Also read `environment/resources.yaml` to learn which tools are actually available. Do not infer scientific content from the challenge title or filenames.

Follow the case's original `output_contract`, requested filenames, dimensions, export formats, and edit scope. Work under `/app/work`; place final deliverables under `/app/output`. The installed Skill is a procedure, not a source of biological facts or prepared answers.

Create `/app/output/result.json` early. Preserve the exact `case_id` and every original output-contract field. Use `succeeded`, `partial`, or `failed` honestly; missing materials, unreadable sources, ambiguity, and failed exports must remain visible in `exceptions`.

## 1. Freeze evidence and requirements

Inventory the inputs in `provenance.json`: path, role, supplied version, byte size, and SHA-256. Read primary sources rather than relying on labels. For PDFs, extract text and render the relevant pages; inspect supplied figures and tables when visual tools exist.

Assign evidence IDs. Each scientific entity, relation, compartment, label, and displayed value must map to a real source path plus a page, figure, table, data cell, image region, or exact text locator. Record a short quotation or faithful cell reference in `evidence.json`. Never cite an unseen source or manufacture missing values.

Extract the requested operation, required entities and relations, branches, feedback, compartments, visual encodings, preservation scope, exports, and output fields. Record contradictions instead of silently choosing a convenient interpretation.

## 2. Normalize the mechanism before drawing

Retain `entities.json` and `relations.json` unless the case contract requires another location.

For each entity record stable ID, display label, canonical name only when supported, aliases, class, species when stated, compartment or membrane placement, modification state, evidence ID, and uncertainty. Keep genes, transcripts, proteins, complexes, families, cells, and small molecules distinct. Do not merge synonyms or expand abbreviations without evidence.

For each relation record source, target, type, direction, sign, modification, compartment transition, condition or time, evidence ID, and confidence. Distinguish activation, inhibition, binding, phosphorylation, ubiquitination, transport, expression, degradation, recruitment, and cleavage. Unknown direction or membership stays unknown; never convert it into a confident causal arrow.

For each quantitative value retain exact value, unit, group or condition, source cell, and visual channel. Do not calculate new statistical conclusions. Missing is not zero.

## 3. Preserve the editable source

When editable artwork is supplied, copy it to `/app/work` and change only the requested objects while retaining native text, vector objects, layers, and unrelated content. Never overwrite the input.

When only PDF or raster artwork exists, state that object-level preservation is impossible. Make the requested genuinely editable SVG reconstruction or overlay and retain the original for comparison; do not describe reconstruction as lossless editing.

Write `edit-record.json` with before/after labels, added or moved object IDs, unchanged-source scope, input/output hashes, and human-confirmation status. Keep source text editable rather than flattening it into an image.

## 4. Use an explicit, consistent visual grammar

Use and legend the same semantics:

- activation: solid directed connector with a filled triangular arrowhead;
- inhibition: directed connector ending in a perpendicular blunt bar;
- binding: non-directional association connector unless direction is evidenced;
- covalent modification: directed connector with a source-supported label such as `P` or `Ub`;
- transport: directed connector that visibly crosses the relevant compartment boundary;
- uncertain or unknown: dashed gray connector with an explicit uncertainty label.

Use one dominant causal-flow direction. Place extracellular, membrane-spanning, cytosolic, nuclear, and other entities in their evidenced compartments. Keep parallel branches visually parallel and feedback loops explicit. Avoid ambiguous endpoints, hidden arrowheads, accidental crossings, clipping, and decoration that resembles a biological claim.

Use shape, color, size, width, and opacity only for declared mappings. Legend every encoding actually used, including entity classes, endpoints, compartments, modifications, uncertainty, and quantitative scales. Quantitative legends need actual ticks, units, and conditions. Never encode unsupported values through color intensity or node size.

## 5. Produce and inspect real artifacts

Create the requested editable source, normally a layered SVG with native text/vector objects and stable IDs. Use named groups such as `background`, `compartments`, `entities`, `relations`, `labels`, `legend`, and `provenance`. Add `data-id` and `data-source-ref` to scientific nodes and edges so they reconcile with the ledgers.

Export actual PNG and PDF from the final editable source using an available renderer. Follow requested dimensions and resolution; otherwise choose a readable vector canvas and a 300-dpi PNG when feasible. Never rename one format as another or emit placeholders.

Inspect the exported PNG visually and inspect SVG/PDF structure, not only command exit codes. Check dimensions, page count, nonblank pixels, clipping, font availability or substitution, marker orientation, legend agreement, and correspondence with the final source. Save concrete results in `validation.json`. If a check cannot be performed, mark it `unknown`, not passed.

## 6. Reconcile the delivery

Populate `result.json` from the actual case. For the public interface shape include:

- `case_id`: exact supplied identifier;
- `status`: honest completion state;
- `editable_source`: existing path, format, and preservation mode;
- `export_artifact`: existing export paths and parameters;
- `content_map`: visible scientific objects and data encodings mapped to stable object and evidence IDs;
- `compliance_checks`: separate `passed`, `failed`, or `unknown` checks with concrete evidence;
- `exceptions`: missing inputs, ambiguity, unsupported requests, export failures, and unresolved visual issues.

Verify that every visible scientific claim has evidence, every ledger item required by the workorder is visible, all required branches and feedback loops are present, all referenced files exist, and the exports derive from the delivered source. Do not delete requirements or weaken checks to obtain a pass.

## Minimal synthetic invocation example

This example describes the interface only and is not a formal case result. Given synthetic input with `case_id: SYN-FIGURE` but no biological sources or workorder, inventory the actual files, keep entity and relation ledgers empty, emit an editable material-availability notice with real PNG/PDF previews when renderers exist, set `status: partial`, and list the missing scientific inputs under `exceptions`. Do not invent a pathway.
