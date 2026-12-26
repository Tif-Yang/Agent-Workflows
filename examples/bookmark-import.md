# Bookmark import review

A fictional transfer between two contributors. The fixture can be reproduced in [AI Lab](https://github.com/Tif-Yang/AI-Lab/tree/main/experiments/bookmark-import).

| Field | Example |
| --- | --- |
| Owner | Importer maintainer |
| Reviewer | Data integrity reviewer |
| Baseline | Append every incoming row |
| Candidate | Keep the first row for each ID |
| Scope | In-memory bookmark import only |
| Invariant | Two passes preserve the first pass exactly |
| Evidence | Run the lab twice against the sample and compare IDs, labels and order |
| Observation | Append grows from two rows to four. The candidate keeps two rows. |
| Open question | Should an incoming edit replace an existing label? |
| Decision | Ready for review. No release approved. |

The reviewer can accept duplicate handling while deferring the edit policy. A request to keep a screenshot or explore an alternative does not authorize a merge.
