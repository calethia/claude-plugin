# Tabletop format

## Inject structure

| Field | Content |
|-------|---------|
| Scenario time | `T+00:00`, `T+00:20`, and so on. |
| Facts | What the team sees. Use invented hostnames, accounts, and data. |
| Questions | What do you do now? Who do you tell? Which plan section applies? |
| Plan check | The plan section that the inject tests. |

Plan five to seven injects: detection, triage and severity, containment, communication and
notification, recovery, and the post-incident review.

## Report layout

```markdown
# Incident response tabletop: <date>

## Participants
| Name | Role |

## Scenario
Title, summary, systems touched, plan sections tested.

## Timeline
| Wall-clock time | Scenario time | Inject | Response (speaker) |

## Gaps
Numbered. Each gap cites the inject and the plan section.

## Actions
| # | Action | Owner | Due date |
```

## Rules for the record

- List only the people who took part. One participant gives one row.
- Quote or summarize answers from the participants. Mark a missing answer as `No answer`.
- State "No gaps found" only when the participants named an owner and a plan section in every
  inject.
