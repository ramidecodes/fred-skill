# {{DECISION_ID}} — {{TITLE}}

Create this file only after the ADR bar: cross-slice architecture, a release
boundary, a security/compliance/regulatory constraint, or explicit supersession
of a prior decision record. Slice acknowledgments stay on the owning FRED.
Priority reshuffles stay on the roadmap and, when present, the current cut.

Status stays `proposed` until the product owner accepts it. External trackers
may mirror this id after the file exists in the repo. They do not allocate it.

| Field | Value |
| --- | --- |
| **id** | `{{DECISION_ID}}` |
| **title** | {{TITLE}} |
| **status** | `proposed` \| `accepted` \| `superseded` |
| **date** | {{YYYY-MM-DD}} |
| **supersedes** | {{PRIOR_DECISION_IDS_OR_NONE}} |
| **superseded_by** | {{LATER_DECISION_ID_OR_NONE}} |

## Context

{{WHY_THIS_DECISION_IS_NEEDED}}

## Decision

{{WHAT_WAS_DECIDED}}

## Consequences

{{WHAT_FOLLOWS_POSITIVE_AND_NEGATIVE}}

## Supersession

When this record replaces another, set **supersedes** before acceptance. On
acceptance, set each replaced file to `status: superseded` and set its
**superseded_by** to this id. A later id or date does not retire the older
file by itself. A partial amendment names the clauses it replaces and leaves
the rest of the prior record in force.

## Links

- Related FREDs: {{FRED_IDS_OR_NONE}}
- Related docs: {{ARCHITECTURE_OR_GUIDE_LINKS_OR_NONE}}
- Current cut, when this record changes a release boundary: {{CURRENT_CUT_LINK_OR_NONE}}
