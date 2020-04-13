![](https://github.com/HarelKahani/T-Talk/blob/master/UC_img/The_Witch.png?raw=true)

# Use-Case 1
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Choose scenario   |
| Goal  |  Multiple scenarios allowing choice |
| Brief Description  | Choose from a predefined scenario pool a game scenario  |
| Actor’s |  Therapist , Data Base |
| Pre Conditions | None   |
| Basic Flow | 1.Click 'Choose scenario' <br> 2.Select the wanted scenario <br>|
| Alternate Flow’s |  None |
| Exception Flows | None |
| Post Conditions |  Scenario is selected and saved |
<br>
<br>

# Use-Case 2
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Start Game   |
| Goal  |  Begin Therapy by Starting the Game sequence |
| Brief Description  |  Load chosen scenario to game sequence , start game sequence  |
| Actor’s |  Therapist , Data Base, Child |
| Pre Conditions | Choose Scenario, Child connected    |
| Basic Flow | 1.Scene shown by both child and therapist <br>2.child find error <br>3.child fix error <br>4.Therapist approve or decline |
| Alternate Flow’s |  None |
| Exception Flows |  None |
| Post Conditions |  None  |
<br>
<br>

# Use-Case 3
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Find error |
| Goal  | Find error on the scenario |
| Brief Description  | From all the errors on the scenario, select a specific one |
| Actor’s | Child, Database |
| Precondition's | None |
| Basic Flow | Click on error on the scenario |
| Alternate Flow’s | None |
| Exception Flows | Not an error |
| Post Conditions | Progress on the path (according to the color) |
<br>
<br>

# Use-Case 4
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Fix error |
| Goal  | Fix error from predefined images |
| Brief Description  | Fix error after finding it on 'find error' |
| Actor’s | Child, Therapist |
| Precondition's | Find error |
| Basic Flow | 1. Click on error <br> 2. Choose proper fix<br> |
| Alternate Flow’s | None |
| Exception Flows | None |
| Post Conditions | ???? |
<br>
<br>

# Use-Case 5
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Not an error |
| Goal  | Alert and offer retry on wrong error click |
| Brief Description  | When clicking on an invalid error, alert will be shown and retry will be offered |
| Actor’s | Child, Therapist, Database |
| Precondition's | Find error |
| Basic Flow | 1. Click on error <br> 2. Show invalid<br> 3. Retry<br> |
| Alternate Flow’s | Skip by therapist |
| Exception Flows | None |
| Post Conditions | ???? |
<br>
<br>


# Use-Case 6
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Review Session |
| Goal  | Review session summary |
| Brief Description  | The therapist can review the summary of the session |
| Actor’s | Therapist |
| Precondition's | The game ended |
| Basic Flow | 1. Press 'Review Session' button <br> 2. Review summary of session<br> 3. Press 'Close' Button <br>|
| Alternate Flow’s | None |
| Exception Flows | None |
| Post Conditions | Therapist exit session review |
<br>
<br>

# Use-Case 7
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Send Review |
| Goal  | Send session’s review |
| Brief Description  | Therapist send by email the summary of the session |
| Actor’s | Therapist |
| Precondition's | Session was reviews |
| Basic Flow | 1. Press ‘Send Review’ button  <br> 2. Send review of session<br> 3. Receive session’s review by email<br>|
| Alternate Flow’s | None |
| Exception Flows | None |
| Post Conditions | Email with session’s review is received |