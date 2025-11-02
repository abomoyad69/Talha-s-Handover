# Bug Fixing Guide

First things first: Figure out if it's a rule-based bug or something else.

## Rule-Based Bugs

### Step 1: Understand the Business Logic
1. Talk to the survey designer
2. Understand what the rule SHOULD do
3. Check how it's actually behaving

### Step 2: Debug Strategic Points

Here's exactly where to look and what to do:

#### Message Box Issues
When random dialogs pop up:
```javascript
// 1. Open Chrome DevTools (F12)
// 2. Find ShowMessage function and set breakpoint:
function ShowMessage() {
    // When it breaks here, check:
    // - The call stack (who called ShowMessage?)
    // - Was it triggered by a rule? Which one?
    // - What's the message content?
}

// Pro tip: Add this temporarily to catch all calls:
console.log('ShowMessage called from:', new Error().stack);
```

#### Visibility Problems
When questions hide/show incorrectly:
```javascript
// 1. Get the question ID first:
// Right-click -> Inspect -> Find id in HTML

// 2. Set conditional breakpoint in:
_JSQuestioner.prototype.VisibleQuestion
// Condition: questionID === 'your-question-id'

// 3. Check current visibility state:
console.log(objQuestioneer.Visibility);

// 4. Track rule execution for this question:
_JSQuestioner.prototype.ValidateRule

```


### Pro Tip
Most problems come from:
1. How rules are written
2. How Runtime translates them

**Golden Rule:** Always try fixing from the business/rules side first. Code changes are your LAST resort.

## Non-Rule Bugs

### Design Issues
- Easier to spot
- Hand off to Design Team
- [Contact Design Team](../../reference/contacts.md)

### Database Issues
- Debug and document
- Work with [Database Team](../../reference/contacts.md)

### Core System Issues

**BE EXTRA CAREFUL HERE**

1. **Minimize Changes**
   - Make smallest possible edit
   - Document EVERYTHING

2. **Test Aggressively**
   - Test your specific fix
   - Test related functionality
   - Get survey designers to test edge cases
   - Ask them to design tests that might break your fix

## The Golden Rules
1. Check existing implementations first
2. Test more than you think you need to
3. Document what you found and fixed

## Related Resources
- [State Management Guide](../debugging-shortcuts/state-management.md)
- [Custom Development](custom-development.md)
- [Common Issues](../../reference/recurring-issues.md)
