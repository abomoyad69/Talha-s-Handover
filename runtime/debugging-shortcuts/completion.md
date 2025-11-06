# Completion — Debugging Shortcut

Concise steps to find and fix record completion issues in Runtime.

## When completion issues happen
- After "Execute all rules" runs (most common).
- With multiple nested groups/records (e.g., Building → Floor → Family → Members).
- When preloaded data doesn't match the question type (e.g., string in a number).
- When Runtime incorrectly treats a question as visible/enabled and thus required.

## Quick checklist
1. Reproduce the problem (empty survey or with preloaded data).
2. Inspect the UI to identify which question/group/record behaves incorrectly.
3. Use the browser console and breakpoints to trace the cause.

## If the problem happens on a fresh scenario (from-scratch)
- Search and inspect these functions:
  - _JSQuestioner.prototype.getCompletionStatus — runs when a record's status is evaluated.
  - _JSQuestioner.prototype.ChangeValue — used for most questions.
  - _JSGrid.prototype.ChangeValue — used for grid questions.
  - _JSQuestioner.prototype.ExecuteGroupsStatus — loops records to compute status.
  - _JSQuestioner.prototype.__SetGroupVisibiltyStatus — updates visibility-related status during input changes.
- Add conditional breakpoints where status changes or values are set to follow the execution flow.

## If the problem appears after loading data / ExecuteAllRules
- Open _JSQuestioner.prototype.ExecuteAllRules and set breakpoints where variable "Completed" is assigned false. Refresh and wait for the breakpoint to latch — that location is likely responsible.
- Log objQuestioneer.Visibility in console and navigate to the path for the problematic record to compare states across records especially the first one.
- Inspect objQuestioneer.Elements to find questions (keys start with `Q<id>` like `Q73817481731`) and groups (arrays like `6872173615: []`). Use this to verify values/state per record.
- If a preload type mismatch is suspected, search for and debug function CheckValidity.

## If the problem appears after loading data / ExecuteGroupsStatus
- Open _JSQuestioner.prototype.ExecuteGroupsStatus to check what it does
- Focus on the _JSQuestioner.prototype.__SetGroupVisibiltyStatus function to debug the completion issue and log and track every place that changes the "Completed" flag to false and investigate the reason

## Nested groups / per-record differences
- When multiple nested records exist, each record may have different visibility/state. Walk the elements tree (objQuestioneer.Visibility / objQuestioneer.Elements) to compare the problematic record against a working record. A working record can be the first record most of the time.

## Tips
- Use conditional breakpoints with element IDs to limit noise.
- Log rule/rule-conditions that run during ExecuteAllRules to pinpoint the rule causing the change.
- Remember Runtime behaves as one large form — a single invalid value or mistyped type can block navigation even if the UI looks correct so go to CheckValidity and check things out.

## Fallback: custom fix
If all debugging fails you can add a targeted runtime fix. Keep it minimal and avoid affecting other generic runtime behavior. See the guide:
- [runtime/how-to/custom-development.md](../how-to/custom-development.md)
