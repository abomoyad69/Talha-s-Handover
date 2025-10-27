Expressions are the cursed language of Runtime.

It might look super hard to read and distinguish but once you know all the indicators meanings it will become easier.

Expressions are the complex form of Rules, they get formulated once you add actions like setValue, math operators or add a where index on condition or action.

Examples will make it much more easier: 

    - "$Q1912664021015$^('1003')" => QuestionID: Q1912664021015, the $<QID>$ is the wrapper for questions the starting $ and the ending $, ^ is the setValue representation it means set, ('1003') is the value to be set. So in short it means, `set the value 1003 inside the question "Q1912664021015"`
    - "CALC(8153723569557:Tota_nonfin_assets=Lands_nonfin…nonfinancial_OTHER_2+Assets_nonfinancial_OTHER_3" "CALC" is the function used to calculate, this 8153723569557 number is the target id to put the value after calculation and this is it's code: Tota_nonfin_assets,  the rest "Lands_nonfin…nonfinancial_OTHER_2+Assets_nonfinancial_OTHER_3" is the formula that runs and calculates and sets the value inside the first element.
    - "$Q2138241043178$^($Q3894048700097$+$Q4642066409774$+$Q4238352914678$+$Q1098480187196$+$Q2366172685436$+$Q6197229497254$+$Q4388573700231$)"
    - "7523450386364#8627876164877#4119528523739" separation character is # and it separates all the 
    - "$Q7486307750041$^(GetCurrentDateOnly())" the way of calling predefined function inside the setValue 
    - "6786780953852-3001#3002#3003#3004#3005#3006" using a question to hide/show it's answers <questionID>-answerValue1#answerValue2#answerValue3
    - "7233901987002,3306823626078,6445532759067" go to path action value, page is first then tab then the section, it can by dynamic depending on your survey levels
    - $Q3370237453462$^(100*$Q5732673815454$/$Q7556611600323$)
    - "$Q7750029918179$^($Q9785439423593$*0.15@$Q7384077573081$=='4'@)" set the value of this question "Q9785439423593" multiple it with 0.15 at the 4th index of the sequence question "Q7384077573081" and put it inside Q7750029918179


    "#" is the separation character
    "@" the "where" or the specific index part of the expressions
    "CALC" is the predfined function name you can find it in the Runtime code for calcultating purposes
    "GetCurrentDateOnly" predfined utlitiy function name to Get Current Date Only you can find it at code
    "-" separates the questions from it's answers like in the example
    "," separates the paths at the Go To Path Action 
    "^" set value indicator
    "$ $" wrappers of question ID


Places to debug them in code:
    - _JSQuestioner.prototype.ValidateRule: search for ExecuteExpression
    - _JSQuestioner.prototype.ExecuteExpression is the main function and it has all the things you need inside it's scope
    - _JSQuestioner.prototype.GetExpressionElements can be tricky but it helps to debug it at expressions
    - function GetCurrentDateOnly Check it and check other utility ones
    - function CALC to check it's implementation, it's easy to follow



Tips:
    - If there is an issue with expressions, always check if the expression looks valid because if it does not look valid, Runtime won't run it and it won't show the error correctly 
    - Be patient 