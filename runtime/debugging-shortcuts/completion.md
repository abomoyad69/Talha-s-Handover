This document explains a shortcut for how to solve completion issues faster than sitting there and just click next next next till you lose your patience

Completion issus happen a lot in Runtime, we have to deal with them unforutanltly, there are multiple places to look for completion issues at the code.

When a completion issue happens:
    - After execute all rules (The most common type due to rules mainly)
    - When There are multiple nested groups inside each other, this causes completion to be affected correctly at only one record and ignore the rest (also depends on how rules are executed)
    - If a data is preloaded (Upload Sample mainly) and it does not fit the type at rendering, for example a string is loaded in a number's question, it does not show where the error is but at the CheckValidity function it returns false as incomplete
    - Runtime sometimes sees a question visible/enabled when it should not, and that tells the getCompletionStatus function to count that question's value as a required field for our record completion.

Whenever a QA tells you about a completion bug you can go and enter the survey. It could go two ways, the first one is that you do a scenario from scratch (empty survey) and fill it whatever you want and it does not complete for some reason, for this scenario we might check these lines: 

    - Search for _JSQuestioner.prototype.getCompletionStatus, this function runs whenever a record is about to change status
    - Search for _JSQuestioner.prototype.ChangeValue for most questions and _JSGrid.prototype.ChangeValue for Grid usages
    - Search for _JSQuestioner.prototype.ExecuteGroupsStatus this function runs a loop for every record that was touched in the tree of data elements at Runtime and tries to calculate it's status
    - Search for _JSQuestioner.prototype.__SetGroupVisibiltyStatus this function does the most part of changing status while there is change in inputs 


The second way for a completion bug to happen is that a data is loaded and might be completed before the issue happens and when opened again the executeAllRules runs and creates a problem. This applies in case of the survey was completed => executeAllRules => incomplete or incomplete => executeAllRules => completed, for this case we can check these parts:

    - Go to _JSQuestioner.prototype.ExecuteAllRules and search for everyplace that changes the value of the variable "Completed" to "false" and put a breakpoint on it then refresh the page and wait for latching, the place that has the "Completed = false" will be the reason why the survey is not completed after executeAllRules 
    - If there are nested groups and records like "Building => Floor => Family => Members" there might be a difference at state for each record, to check these differences, first log the objQuestioneer.Visibility global variable and follow the path to where your record that has the problem and check if the value of the question that has the problem is different than the first record.
    - objQuestioneer.Elements is a global variable that you should know how to deal with, log it in the console and walk through it, you will find each questions starting with `Q` example: "Q579375135281" is the property name of the question at the Elements object, groups are represented as keys that has arrays inside them
    - Don't forget that Runtime is just one Big form, and sometimes navigation won't work because of mistype or a value mismatching the type of the question like a string coming to a number field, at these cases the page will be complete but you still wouldn't be able to navigate, you can search for "function CheckValidity" and debug it there.



If you tried all above and still no solution, don't worry There is a third way to fix completion issues, it is the custom way, I don't personally like it, but it works.

It's easy to write custom development, just make sure your added code does not affect any other generic parts of Runtime, You will find a guide on how to runtime\how-to\custom-development.md


