This document explains a shortcut for finding which rule is causing an issue after executing all rules.

Execute all rules happens when: 
    - Open a survey (survey with data so there will be something for the Runtime to execute rules upon).
        - Open survey at CallCenter (CallUnit ot Revision)
        - Open survey at Admin (Revision)
        - Open building at tablet in field management 
        - Open private survey at Landing Page

First of all know what the issue is from the QA.

For example, it shows Tabs (Controls) that shouldn't be shown when you open the survey.



Steps to determine the problem ASAP:
    - Open the survey in any mode (Readonly or Edit)
    - Once loaded go to the element that is shown but should be hidden
    - Inspect it and get it's ID
    - Determine which type are you dealing with (Control, Question, Group etc..)
    - Go to objQuestioneer.ValidateRule function (you can type it inside the console and click on it, it will send you directly to the function implementation)
    - Search for the action that relates to the problem, for example:
        - If an element is shown in a wrong way and it is a Control, go to VisibleControl where it's second parameter is true (means show control, if false it means hide control but it uses the same function )
        - If an element is enabled but it should be disabled and it's a question, go to DisableQuestion function with the second parameter (false)

    - Once you found the line of the calling of your action, add a breakpoint there and make it a conditional breakpoint where it stops at a specific ID for example:
        - At this line: 
                                if (this.VisibleControl(actions[a].AId, true, actionGroupInds, deleteOnHide) === false)
        - I added a conditional break point that says this: "actions[a].ID.includes('9678004045083')" so it stops only if this element is affected and it's already put at the line that has the second parameter of "true" (show control)

    - Once the breakpoint latches, you can log the current rule being run by logging at the console "rules[x]"
    - Log every breakpoint latch at that line and give all the rules that ran there, and give them to the QA or Survey Designer to debug them from a business side.
    - Your job is done here.

    A video of this exact issue will be available for you to watch, it was an Economic Survey Phase 6 issue regarding show/hide control.


    a video called execute-all-rules.mp4 is found at the root ./videos/ folder

