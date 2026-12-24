<!-- GENERATED FILE: written by `organvm context sync --write`. Do not edit; changes are overwritten. -->

# ORGANVM system context: editorial-standards

## System Context (auto-generated — do not edit)

**Organ:** ORGAN-V (Public Process) | **Tier:** standard | **Status:** PUBLIC_PROCESS
**Org:** `4444J99` | **Repo:** `editorial-standards` | **Delivery:** `reference-only`

### Edges
- **Produces** → `ORGAN-V`: editorial-governance
- **Produces** → `ORGAN-V`: frontmatter-schema
- **Produces** → `ORGAN-V`: essay-templates
- **Consumes** ← `organvm-iv-taxis/schema-definitions`: schema at `2c2b7c8b0e841a4abde82230be88524d43f9b3c2`
- **Consumes** ← `4444J99/organvm-engine`: project-record-validator at `5a11b04b663dc6936c3c300dd679e1987e8e66e9`

### Siblings in Public Process
`public-process`, `github-config--organvm-v-logos`, `analytics-engine`, `essay-pipeline`, `reading-observatory`

### Governance
- *Standard ORGANVM governance applies*

*Last synced: 2026-12-23T03:04:18Z*

## Active Handoff Protocol

If `.conductor/active-handoff.md` exists, **READ IT FIRST** before doing any work.
It contains constraints, locked files, conventions, and completed work from the
originating agent. You MUST honor all constraints listed there.

Handoff files should include metadata at the top:
- `created_at`: UTC ISO-8601 timestamp
- `expires_at`: UTC ISO-8601 timestamp, normally within 48h of creation

If the handoff says "CROSS-VERIFICATION REQUIRED", your self-assessment will
NOT be trusted. A different agent will verify your output against these constraints.

## Session Review Protocol

At the end of each session that produces or modifies files:
1. Run `organvm session review <id>` with this session's own ID to get its summary (`--latest` may pick another agent's session)
2. Check for unimplemented plans: `organvm session plans --project .`
3. Export significant sessions: `organvm session export <id> --slug <slug>`
4. Run `organvm prompts distill --dry-run` to detect uncovered operational patterns

Transcripts are on-demand (never committed):
- `organvm session transcript <id>` — conversation summary
- `organvm session transcript <id> --unabridged` — full audit trail
- `organvm session prompts <id>` — human prompts only

## Agent Context (auto-generated — do not edit)

This repo participates in the **ORGAN-V (Public Process)** swarm. Delivery: `reference-only`.

### Active Subscriptions
- Event: `essay.published` → Action: Validate published essay against quality rubric

### Production Responsibilities
- **Produce** `editorial-governance` for ORGAN-V
- **Produce** `frontmatter-schema` for ORGAN-V
- **Produce** `essay-templates` for ORGAN-V

### External Dependencies
- **Consume** `schema` from [`organvm-iv-taxis/schema-definitions`](../../../organvm-iv-taxis/schema-definitions/CLAUDE.md) at `2c2b7c8b0e841a4abde82230be88524d43f9b3c2`
- **Consume** `project-record-validator` from [`4444J99/organvm-engine`](../../../meta-organvm/organvm-engine/CLAUDE.md) at `5a11b04b663dc6936c3c300dd679e1987e8e66e9`

### Governance Constraints
- Adhere to unidirectional flow: I→II→III
- Never commit secrets or credentials

*Last synced: 2026-12-23T03:04:18Z*
