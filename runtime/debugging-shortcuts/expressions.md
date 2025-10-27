# Expressions — Runtime Cheatsheet

Expressions are the compact rule-language Runtime uses for setValue, calculations, conditional indexing, and path actions. They look dense at first but are consistent once you know the tokens.

## Quick overview
- Expressions are generated when a rule contains actions like `setValue`, math operators, or a `where` index.
- Read them left-to-right: target → operator → value/formula/indices.

## Common tokens
- `$Q<id>$` — question wrapper (e.g. `$Q1912664021015$`)
- `^` — set value operator (setValue)
- `CALC(...)` — calculation function, result written to the specified target
- `@` — where / index specifier for sequence questions
- `#` — separator used for lists of answer values
- `-` — separates question ID from answer value(s) in show/hide by answers
- `,` — path separator for GoToPath actions
- `()` — function call or grouped expression

## Examples (annotated)
- `$Q1912664021015$^('1003')`  
  Set literal `1003` into question `Q1912664021015`.
- `CALC(8153723569557:Tota_nonfin_assets=Lands_nonfin_OTHER_2+Assets_nonfinancial_OTHER_3)`  
  Calculate formula and store result in target `8153723569557` (code `Tota_nonfin_assets`).
- `$Q2138241043178$^($Q3894048700097$+$Q4642066409774$)`  
  Set target to the sum of two questions.
- `7523450386364#8627876164877#4119528523739`  
  List separated by `#`.
- `$Q7486307750041$^(GetCurrentDateOnly())`  
  Set current date via utility function.
- `6786780953852-3001#3002#3003#3004#3005#3006`  
  Question `6786780953852` with answer values to match (show/hide by answers). `<questionID>-answerValue1#answerValue2#answerValue3`
- `7233901987002,3306823626078,6445532759067`  
  GoToPath action: page, tab, section (position/order depends on survey structure).
- `$Q3370237453462$^(100*$Q5732673815454$/$Q7556611600323$)`  
  Arithmetic expression stored into a question.
- `$Q7750029918179$^($Q9785439423593$*0.15@$Q7384077573081$=='4'@)`  
  Multiply a value by 0.15 at a specific index (the `@...@` part) and set it into the target.

## Where to debug in code
- `_JSQuestioner.prototype.ValidateRule` — search for `ExecuteExpression`
- `_JSQuestioner.prototype.ExecuteExpression` — main expression executor
- `_JSQuestioner.prototype.GetExpressionElements` — parses elements referenced by expressions
- `GetCurrentDateOnly` — utility function for date expressions
- `CALC` — look here for calculation implementation

## Debugging tips
- Validate the expression text first — invalid expressions are often ignored by Runtime with no clear error.
- Use conditional breakpoints on the expression executor with the target `Q` id to reduce noise.
- Inspect `objQuestioneer.Elements` and `objQuestioneer.Visibility` to compare states per record when sequences/nested groups are involved.
- Be patient: expressions can chain (setValue can trigger other rules).

## Summary
Learn the tokens (`$`, `^`, `@`, `#`, `CALC`, function calls), read examples, and debug in `ExecuteExpression`. Once you know the building blocks, interpreting and fixing expressions becomes straightforward.