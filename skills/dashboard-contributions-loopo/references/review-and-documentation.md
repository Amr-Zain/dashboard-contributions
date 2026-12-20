# Review and documentation

Use this guide when asked what an app supports today, what pattern to choose,
or how contributors should create and edit a dashboard feature.

## Build an inventory from evidence

1. Inventory registered routes, resource surfaces, and their permissions. Note
   dedicated routes and custom overrides as well as generated modules.
2. Trace actual configuration through factories, defaults, registries, and any
   direct rendering. Inspect the form fields, list columns, detail sections,
   API adapters, and tests. A type declaration alone establishes the contract.
3. Record registered app uses, component or package support, host restrictions,
   and options with no observed use. Check each app's loading path independently.
   For rarely used or missing types, state what was searched and where an
   author would start.
4. Compare the pattern as a user experience and as code. Give the contributor a
   decision, a real example, and the work needed to support it.

| Item              | Evidence to record                                                      | Example observation                                                                |
| ----------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Field or renderer | Value shape, options source, validator, create/edit consumer, transport | A searchable lookup stores a numeric ID and needs saved-label hydration.           |
| Column or filter  | Registration, source field, generated type, query mapping               | A status field is a row badge and a static filter that maps to a backend enum.     |
| Detail surface    | Actual route, renderer, query, and action gates                         | A preview uses list-row fields. The detail route loads private history separately. |
| Shared option     | Contract, renderer, host seam, and known consumers                      | A direct table supports row expansion. The generated host offers an inspector.     |

## Evaluate the pattern

| Lens           | Ask                                                                                                                                      |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Usability      | What task does the pattern make easier? Can a user find the right record, resolve a field error, or recover from failure?                |
| Accessibility  | Can users complete the flow with keyboard, assistive labels, visible focus, and textual states? Do overlays return focus to the trigger? |
| Responsiveness | Where do long names, filter controls, tables, and secondary actions go on narrow screens or in another writing direction?                |
| Code ownership | Which layer owns the data, renderer, query, permission, and lifecycle? Can a local extension reuse that path?                            |
| Correctness    | Do create/edit, empty values, pagination, permissions, retry, and mutation refresh hold for real data?                                   |
| Evidence       | What was observed in source, established by automated tests, or verified in a running client?                                            |

Prioritize documented findings that affect user outcomes or implementation
decisions. Tie proposed improvements to the scope and evidence. When a source
review suggests a visual issue, describe what a running-session check should verify.

## Write the contribution guide

Use the owning documentation. Start with a task-to-file map, followed by an
add/edit walkthrough. Link to actual modules, adapters, tests, and package
contracts. Provide a field and column selection matrix with app uses and
shared-only options where discovered. Show custom and generated page paths,
permission boundaries, and the verification needed for each kind of change.

For each example state which screen uses it, when to reuse it, and where the
cost or limitation appears. For an audit, mark an unobserved option as such
and explain what was searched. Keep source-supported findings separate from
suggested UX changes and runtime outcomes.

## Maintaining this base

Compare the serializable contract, engine implementation, runtime host checks,
app registry, schema consumers, and adjacent tests. Report shared-only features
separately from those available in generated CRUD or exercised by a demo.
A preserved legacy template is a visual reference, not evidence of new engine
support. Demo documentation can drift from code: one demo doc names a
shared figure function that no longer exists. Grep for every symbol before you
quote it in a guide or a skill. The BRD demo shows local patterns; it is not
evidence that an API supports them. Likewise, source or unit tests do not establish API/browser outcomes.

When extending an interface, update its owning package guide and
`docs/dashboard/{README,patterns}.md` as appropriate. Include the capability
paths and both app differences. Keep version-specific facts in the Loopo skill;
the separately distributed original skill remains unchanged for older bases.
