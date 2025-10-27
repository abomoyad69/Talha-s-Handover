# Execute All Rules — Debugging Shortcut

Short procedure to quickly find which rule causes a UI and Completion issue after "Execute all rules" runs.

## When "Execute all rules" runs
- Opening a survey with data (so Runtime has rules to execute)
  - CallCenter: CallUnit or Revision
  - Admin: Revision
  - Tablet: open building in Field Management
  - Landing Page: open private survey

## Typical symptom
Example: tabs or controls are visible when they should be hidden.

## Quick steps
1. Open the survey (readonly or edit).
2. Locate the element that is shown/hidden incorrectly.
3. Inspect the element and copy its ID.
4. Identify the element type (Control, Question, Group, etc.).
5. Open `objQuestioneer.ValidateRule` (type it in console and click to jump to implementation).
6. Find the action that matches the symptom:
   - Controls: look for `VisibleControl(..., true/false)`
   - Questions: look for `DisableQuestion(..., true/false)` or similar
7. Add a conditional breakpoint on the line that calls the action. Use the element ID in the condition so it only stops for the affected element. Example line:
   ```js
   if (this.VisibleControl(actions[a].AId, true, actionGroupInds, deleteOnHide) === false)
   ```
   Example conditional expression:
   ```js
   actions[a].ID.includes('9678004045083')
   ```
8. When the breakpoint hits, inspect/log the current rule (e.g., `rules[x]`) in the console.
9. Record every rule that latches on that breakpoint and share them with QA or the Survey Designer for business-side debugging.
10. Done — you found which rule(s) affected the element.

## Notes
- Use `true` vs `false` in the action call to determine show/hide or enable/disable semantics.
- Capture a short log of the rule(s) and the conditions that caused them to run.

## Reference
- A video demonstrating this process: `./videos/execute-all-rules.mp4` (at repository root)

