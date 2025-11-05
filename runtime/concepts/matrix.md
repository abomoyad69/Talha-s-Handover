# The Matrix

Hey! This doc will tell you what you need to know about the matrix to work with it.

## Matrix Types in Runtime
We have 2 types:
1. Old Matrix: Uses JSGrid class (the old way)
2. New Matrix: Uses Tabulator (the easier one we'll talk about)

## New Matrix (Tabulator)
Let's talk about this one first cause it's easier to work with:

- Uses [Tabulator library](https://tabulator.info/) - check docs here
- Has our custom mods in `public\scripts\general\utilities\tabulator-handling\index.js`

### How Rendering Works
```mermaid
flowchart TD
    A[Database: Provide Metadata] --> B[Runtime: Start Rendering Controls]
    B --> C{Metadata contains Tabulators?}
    C -- Yes --> D[_JSQuestioner.prototype.RenderAllTabulators]
    C -- No --> E[Rendering continues without tabulators]
    D --> F[Create Data Object & Tabulator Metadata]
    F --> G[Call createTabulatorObject]
```

### Quick Tips
- Just type "tabulator" in your IDE to find all the code - it's written pretty clearly
- Want to understand it better? Create a simple HTML page with tabulator and play around with its functions
- Check our custom mods in the handling file to see how we made it work with Runtime

## Old Matrix (JSGrid)
Found in `public\scripts\js-grid\grid.init.js`

### Key Functions for Debugging
```mermaid
flowchart TD
    A[_JSQuestioner.prototype.DataBind] --> B[_JSQuestioner.prototype.AfterGridDataBound]
    C[_JSQuestioner.prototype._GetGridColumns] --> D[Grid Structure]
    E[_JSGrid.prototype.ChangeValue] --> F[Value Updates]
```

### Important Functions
- `_JSQuestioner.prototype.DataBind`: Handles data binding
- `_JSQuestioner.prototype.AfterGridDataBound`: Post-binding operations
- `_JSQuestioner.prototype._GetGridColumns`: Manages column structure
- `_JSGrid.prototype.ChangeValue`: Handles value changes

## Console Debugging Tips 💡
Hey, you can access both matrix types directly from the console once they're rendered:

### Old Matrix
```javascript
objGrid_<Grid_ID>    // Replace Grid_ID with your grid's ID
```

### New Matrix (Tabulator)
```javascript
tabulator_<GroupIndex>    // Replace GroupIndex with your group index
```

**Pro Tip**: The console is your best friend here! Just inspect any matrix's HTML and try these commands.