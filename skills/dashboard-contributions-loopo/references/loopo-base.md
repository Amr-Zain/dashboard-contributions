# Architecture and UI

## Baseline and source discovery

This release was checked against `Amr-Zain/app-starter`, branch
`feat/loopo-ui-migration`, commit `a00f47b` (2026-12-10). This is a source
baseline, not a minimum version guarantee. Recheck the current checkout:
contracts and host restrictions can evolve independently of this skill.

| Concern                   | Source in App Starter                                                                                                              |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Ownership and checks      | `AGENTS.md`, `docs/architecture.md`, `docs/dashboard/`                                                                             |
| Standard resource         | `apps/{dashboard,provider}/src/features/resources/projects/`                                                                       |
| App host                  | Search `defineSchemaCrudModule` and `schema-crud-module.tsx` in the target app                                                     |
| Local workspaces          | `apps/{dashboard,provider}/src/features/loopo/` (`schemas`, `data`, `handlers`, `legacy`)                                          |
| Contracts                 | `packages/contracts/src/{table-definition,form-definition,resource-view-definition}.ts` (discover actual filenames before opening) |
| Host integration          | `packages/dashboard-runtime/src/schema-{crud,explorer,list-workspace,form-workspace,show-workspace}*`                              |
| Loopo primitives          | `packages/ui/src/components/`, `packages/ui/src/styles/loopo-tokens.css`                                                                  |
| Blocks, charts, templates | `packages/dashboard-ui/src/{loopo,templates}/`                                                                                     |
| Engine behavior           | `packages/{data-table,forms,actions,resource-view}/src/` and their package READMEs                                                 |
| Translations              | `apps/{dashboard,provider}/src/lib/i18n/locales/{en,ar}/`                                                                          |

Paths in this table are repository-relative discovery hints, not files bundled
with the skill. Use `rg --files` and follow exports if a path has moved. Consult
contracts, renderers, app wiring, and tests together; a supported contract does
not prove a host or backend implements it.

## Design system and composition

Find a matching primitive, block, or template before creating a component.
Existing shadcn/Base UI primitives are bridged to Loopo; preserve that bridge.
Use `--fu-*` tokens through utilities such as `bg-fu-surface`, `text-fu-ink`,
`border-fu-line`, and `rounded-fu-lg`. Do not add literal colors, palette
utilities, arbitrary radii, or a second theme. Use semantic status text as well
as color. Use `LoopoIcon` from `@repo/ui/components/loopo-icons`; verify names
against the registry and choose an icon that depicts its label. No decorative
dots before labels or as bullets.

Follow React 19 composition: reuse compound parts with explicit children and
slots, put shared state in the existing owning root/provider, and keep layout
at the appropriate boundary. Prefer separate composed variants over accumulating
boolean modes on a single component. Use ordinary ref props for new React 19
components. If using context, match the project's React 19 provider/consumer
pattern. Do not rewrite unrelated components just to change syntax.

App shells own layout and auth. Dashboard UI owns presentation; engines consume
contracts; dashboard-runtime coordinates them; capabilities own domain behavior.
Import public package exports instead of deep internal renderer paths.

## Extending a schema feature

First ask whether an existing renderer or named registry seam is sufficient.
When a reusable feature requires a new option, update its contract and validation,
engine renderer, runtime/host capability checks, registry or query mapping,
EN/AR labels, a representative schema, meaningful tests, and owning docs as
applicable. Preserve existing serialized definitions and defaults unless the
requested change intentionally migrates them. Run `pnpm examples:check` and
boundary checks for new cross-package integration.

The existing Schema Engine / Legacy Reference showcase toggle uses
`SchemaPageModeBar`, `useSchemaPageMode()`, and `?mode=legacy`. Keep preserved
legacy demos reachable when editing these showcases. Do not add this toggle
to every production CRUD page.

Ingot library access is optional to the skill's packaging. If available, use
its component lookup and `audit_ui` according to project instructions. Never
embed API keys, credentials, or machine-specific MCP configuration in schemas,
examples, or this skill. A local token scan is not an Ingot `audit_ui` result.
