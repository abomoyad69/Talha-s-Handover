
# State Management in Runtime

This document explains Runtime's state management system, focusing on the global Visibility object that manages the state of all elements in the system.

## Core Concept

The `objQuestioneer.Visibility` object is the central state management system that contains visibility and disability states for all elements:
- Questions
- Controls
- Groups
- Pages
- Other UI elements

## State Updates

### When Rules Execute
The Visibility object is updated when rules are executed in these scenarios:
1. Initial survey load (Execute All Rules)
2. Value change events
3. Manual rule execution via survey designer like on navigation

### Inspecting State
To inspect the current state:
1. Open browser console
2. Type `objQuestioneer.Visibility`
3. Examine the object structure that shows all current states

## Key Functions

### State Management
- `objQuestioneer.Visibility` - Global state object
- `_JSQuestioner.prototype.ValidateRule` - Handles all rule actions
- `_JSQuestioner.prototype.__SetGroupVisibiltyStatus` - Critical group visibility handler

### State Retrieval
- `_JSQuestioner.prototype.GetVisibleElmByGroupInds` - Gets current record state
- `_JSQuestioner.prototype.GetVisibility` - Checks element visibility (returns boolean)
- `_JSQuestioner.prototype.GetDisability` - Checks element disability (returns boolean)

### State Modification
- `_JSQuestioner.prototype._SetVisibilty` - Sets question visibility

## Common Issues & Solutions

### Index-Specific Rule Execution
**Problem:** Rules may only work correctly at first index of groups

**Solution:** Check the reference fix at:
```
Path: public\scripts\js-survey\utilities\data-retrieval-and-manipulation\index.js
Line: 2410
Search: "// this edit is for the hide answers at diffrenet groups"
```
The fix uses `JSON.parse(JSON.stringify())` to handle reference issues across indices.

### Rule Reflection Issues
**Problem:** Execute All Rules may not reflect correctly across all records

**Debug Steps:**
1. Check `_JSQuestioner.prototype.GetVisibleElmByGroupInds`
2. Trace record-specific state updates
3. Verify state propagation

### Custom Solutions
For complex cases, consider implementing survey-specific solutions. See [Custom Development Guide](../how-to/custom-development.md) for details.
