# Group Index and Data Persistence

This document explains what a group index is, why we need it, and how records are tracked in Runtime. Language is simple and focused on practical details.

## What is a group index?
A group index is the path that tells you exactly where a record lives in the survey structure.  
Example structure: Building → Floor → Family → Member.

Numeric example (current Runtime):
- groupIndex: `1.0,98687351637.1,87659237412.0,67893798171.3`  
  This means: Building (Root Group = 1.0) → Floor[98687351637] (index 1) → Family[87659237412] (index 0) → Member[67893798171] (index 3) — It means at that Building, The Second Floor, First Family, 4th Member.

Human-readable/key-based example (proposed):
- `Building/Floor[1]/Family[0]/Member[3]`  
  Uses group names + indexes. Easier to read and debug.  


## Why we need it
- To target a specific record in rules (e.g., "only first record is Head of Household").
- To compare records across nested sequences.
- To handle show/hide or row-specific logic (e.g., hide question in second row).
- To keep parent-child relations stable even if order changes.

## Record shape (example)
Each record stores metadata and a reference to its parent (REF_ID). Example:
```json
{
  "ID": 3124,
  "REF_ID": null,
  "Index": 0,
  "GroupIndex": "1.0,98687351637.1,87659237412.0",
  "Status": 2,
  "FirstVisitDate": "2025-10-28T09:00:00Z",
  "EditVisitDate": "2025-10-28T09:05:00Z",
  "EndVisitDate": null,
  "CompletedByUserId": null,
  "SysFlag": 1
}
```

## Status values
```json
{
  "notVisited": 1,
  "visited": 2,
  "completed": 3,
  "deleted": 4
}
```
- Deleted = logical delete (record kept but excluded from rules).
- Deleted records are synced like others.

## Dates and lifecycle
- FirstVisitDate: when record was created.
- EditVisitDate: updated on each edit.
- EndVisitDate: set when record is completed.
- When completed, CompletedByUserId and SysFlag are set.
- For public surveys user id may be null or "-1".

SysFlag examples:
- 1 = FieldManagement / Tablet
- 3 = CallCenter
- 4 = Weblink (public/private)

## Examples of rules
- "Head of Household" only on first member:
  - Condition: GroupName == "Member" AND Index == 0
  - Action: set `IsHead` = true for that record.
- Hide phone question on the 2nd family member:
  - Condition: GroupPath endsWith `/Family[0]/Member[1]`
  - Action: VisibleQuestion(Q_PHONE) = false
- Apply a calculation only for a specific floor:
  - Condition: GroupPath startsWith `Building/Floor[2]`
  - Action: run floor-level aggregate calculation for that building.
- Target by REF_ID when identity matters:
  - Condition: REF_ID == 998877
  - Action: apply updates regardless of current Index (stable across reordering).
- Sequence-specific show/hide (matrix row):
  - Condition: ParentGroup == "Family" AND Index == 1
  - Action: show/hide cells in that row.

## Story examples (how group index helps)
- Story 1 — Debugging a hidden tab:
  - Alice opens a survey and sees Tab B hidden for one building but visible for others.
  - She inspects the element, finds the GroupPath for that building: `Building/Floor[0]`.
  - She sets a conditional breakpoint for rules touching that GroupPath and finds a rule using Index that only matched because siblings were re-ordered.
  - Fix: change rule to use REF_ID so it keeps targeting the correct building even after reordering.

- Story 2 — Rule that should run only for the first member:
  - Bob wrote a rule to mark first member as Head of Household using Index == 0. After import, order changed and the wrong person got marked.
  - Using GroupPath and REF_ID he changed the rule to check a stable household identifier (REF_ID) for the head, preventing future misassignments.

- Story 3 — Sync and public surveys:
  - A public weblink survey loses connection while the enumerator adds records.
  - Because records include GroupIndex and GroupPath and local persistence is enabled, the client restores both representations and syncs correctly when back online.

## Persistence and sync
- Data is sent/received as a whole object (not partial deltas).
- Local saving is required for unreliable clients (public weblinks) to avoid data loss.
- Logical deletions must be included in sync payloads.

## Operational notes
- Reindex siblings when records are inserted or removed (update Index and GroupPath).
- Keep REF_ID stable so parent-child links remain correct even if order changes.
- Maintain a runtime map for fast lookups by ID, REF_ID, GroupPath, and GroupName+Index.
- Expose both numeric index and key path in diagnostics and logs.

## Short summary
Use a hybrid approach:
- Keep numeric indexes for performance.
- Add human-friendly GroupPath for readability and debugging.
- Preserve REF_IDs for stable parent-child relationships.
- Ensure local persistence and include logical deletions during sync.


You can check my raw thoughts about Group index here: [Group Index RAW](../../Runtime-Rewrite/Main%20Modules/Group%20Index/Group%20Index%20RAW.txt)
