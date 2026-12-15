# Owner Actions

Manual-review submissions and ops requests (reports, adjustments, removals, claims) wait for an owner decision. The owner acts by commenting a command on the issue, or by adding a sidebar label.

| Command | Label | Effect |
| --- | --- | --- |
| `/approve` | `approve` | Close as acceptable/actioned. Submission: added to catalog, published, closed with profile link. Removal: listing deleted. Claim: ownership transferred. Adjustment: parseable fields applied. Report: marked actioned (`/approve remove` also removes the listing). |
| `/reject [reason]` | `reject` | Close as rejected/declined with the reason on the record. |
| `/rerun` | — | Submissions only: fresh inspection and scoring, band outcome applied. |
| `/close [reason]` | — | Close with no action. |

Only the repo owner and collaborators can use these. Anyone else's command gets one polite refusal and nothing changes. Approving an already-published submission is idempotent — no duplicate listings.
