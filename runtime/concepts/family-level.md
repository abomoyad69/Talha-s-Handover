# Family-level View (concept)

Simple explanation of the "family-level" view and when Runtime shows only a family instead of the whole survey.

## Overview
Some surveys are collected in different ways (field teams, web links, call centers). Depending on the collection channel we sometimes want the respondent to only see and edit a single family record (and its children) instead of the whole survey tree (Building → Floor → Family → Members). This is the "family-level" view.

## Collection channels
- Field Management (Tablet): full survey access. Enumerator opens and edits Buildings, Floors, Families, Members.
- WebLink (private): link sent to the household. The respondent opens only their Family and that family's Members.
- CallCenter: agent opens one Family (the household they're calling) and can fill it over the phone. Multiple agents can open the same Building but for different Families.

## Why use family-level view
- Limits UI and data to the relevant scope for the user.
- Simplifies navigation for respondents (WebLink).
- Avoids accidentally exposing other households' data.
- Makes CallCenter workflows simpler by opening a single family instance.

## How it works (concept)
- Runtime stores records in the full hierarchy (Building → Floor → Family → Member).
- For WebLink/CallCenter, the runtime rendering layer restricts visible groups to the target Family and its descendants.
- Rules and validations run in the same runtime environment but are scoped to the visible record set.

View / Data access diagram:

| View Type             | Access Level                          | Scope        |
|-----------------------|---------------------------------------|--------------|
| TabletLevelOfView     | Building → Floor → Family → Members   | Full Access  |
| WebLinkLevelOfView    | Family → Members                      | Limited      |
| CallCenterLevelOfView | Family → Members                      | Limited      |

Screen View - Group Hierarchy:
    
    System/Group:   Building ───> Floor ───> Family ───> Members
    │               │               │           │          │
    │               │               │           │          │
    ├─ Tablet:      ✓               ✓          ✓          ✓
    ├─ WebLink:     ✗               ✗          ✓          ✓
    └─ CallCenter:  ✗               ✗          ✓          ✓


## Implementation notes
- A flag or mode indicates family-level rendering (example variable: isFamilyLevelNotRoot).
- The rendering component receives the Family group ID (or REF_ID) and uses it to limit shown groups.
- Use stable identifiers (REF_ID) to target the correct family even if sibling order changes.
- Keep backend data full (with GroupIndex / GroupPath) so sync and reporting remain consistent.

### Tips (where it fits)
- When writing rules that must target one household, prefer REF_ID or GroupPath over Index.
- For debugging: confirm the renderer's REF_ID and isFamilyLevelNotRoot flag, then inspect objQuestioneer.Elements for that branch.
- If a rule behaves differently in family-level mode, check if it assumes full-survey visibility (e.g., "first record" rules).

## Example flows
- WebLink: send URL with token → runtime resolves token to a Family REF_ID → set family-level mode → show only Family + Members.
- CallCenter: agent selects contact → runtime opens the Family by REF_ID → agent fills members over the phone.

## Short summary
Family-level view scopes the UI and runtime to a single Family and its children for WebLink and CallCenter use cases, while Field Management keeps full-survey access. Use stable IDs (REF_ID/GroupPath) and a simple mode flag (isFamilyLevelNotRoot) to implement and debug this behavior.