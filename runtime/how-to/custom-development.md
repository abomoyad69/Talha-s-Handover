# Custom Development in Runtime

Look, sometimes you need custom code. Why? Because:
- Rules aren't working properly for your case
- Designer can't handle what you need
- You need new controls or features

## The Right Way to Do Custom Code

Custom code lives alongside the old code, but:
1. Keep it scoped to specific areas
2. Use hardcoded values (yes, really!)
3. Don't mess with the main flow

### Real-World Example

Check out the "tahdeeth" edits in the `shj_es` branch - perfect example of custom code that doesn't break the main flow. (like if there is an actual flow)

## Practical Examples

### Example 1: Matrix Handling

Here's a totally valid way to handle custom matrix behavior:

```javascript
//* Fix for matrix column cells not appearing in Type of financial services
const staticQatarMatrices = [
    4813894367039, 1059530215755, 9187048145822,
    1157742208201, 3754880605743, 240752439119,
    // ... more IDs
];

// Iterate through each tabulator object
for (let index = 0; index < tabulatorObjects.length; index++) {
    let element = tabulatorObjects[index];
    const isTabulatorVisible = this.GetVisibility(
        VisibilityType.Group,
        element.ID,
        element.groupsIndexes,
        this.GetQuestionPath(element.ID, 'ID').Object.Visible
    );

    // Custom logic for specific matrices
    if (!isTabulatorVisible && !staticQatarMatrices.includes(Number(element.ID))) {
        continue;
    }

    // ... rest of the code
}
```

### Example 2: Static IDs

Global variables are fine for custom work - just be clear about it:

```javascript
// static IDs for Economic Survey
var detailsPageStaticID = 7233901987002;
```

## Important Rules

1. **Keep It Contained**
   - Code will probably only work for one survey/project
   - That's fine! Just be aware of it

2. **Be Explicit**
   - Always mark static/hardcoded values
   - Comment why they exist
   - Name variables clearly

3. **Document Everything**
   - Which survey it's for
   - Why it was needed
   - What it affects