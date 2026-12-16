# Wiki upkeep

Choose the smallest useful scope from the request: specific pages, a topic, a period, or the whole wiki.

Inspect source support, conflicting claims, duplicate pages, stale summaries, and links within that scope. Separate errors supported by evidence from organizational preferences.

For a consolidation, preserve source references and the history of changed decisions. Read inbound links before a rename or deletion. If the tools cannot identify all references, report that limit before a destructive consolidation.

Retire a page instead of deleting it when other pages link to it or when it was true once. Keep its front matter and add two keys. `superseded_by` names the page that replaces it, from the wiki's root, with a leading `/` and without the tools' `wiki/` prefix:

```yaml
status: deprecated
superseded_by: /projects/new-plan.md
```

Note the change in the folder's `log.md`. `search_files` then lists the page last and gives the replacement as `supersededBy`. A page that still links to the retired page gets the warning V36: point its link at the replacement.

For a correction, change claims that the new evidence contradicts. Preserve independent facts. Record uncertainty when sources disagree without a clear later decision.

For a review-only request, return findings and proposed edits. For authorized upkeep, apply the coherent changes with current hashes and verify the result. Expand scope only when a dependency prevents a correct requested change.

Connection imports require their own available pull and verification protocol. A transcript-filing record does not prove that a Connection pull completed.
