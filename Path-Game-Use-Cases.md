# Use-Case Diagram
![](https://github.com/HarelKahani/T-Talk/blob/master/UC_img/The_PathV2.png?raw=true)
# Use-Case 1
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Add Topic include Add Cards   |
| Goal  |  Therapist add session topic by adding card |
| Brief Description  | By adding cards, Therapist build independently session topic for a specific desirable language disability to be treated  |
| Actor’s |  Therapist , Data Base |
| Pre Conditions | None   |
| Basic Flow | 1.Write topic name <br> 2.Add relevant card <br> 3.Save topic <br>|
| Alternate Flow’s |  None |
| Exception Flows | 1. card not added <br> 2.fail to save topic|
| Post Conditions |  Topic is ready to be chosen by therapist |
<br>
<br>

# Use-Case 2
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Upload Picture   |
| Goal  |  Store chosen picture’s in a dedicated data base to be re-used |
| Brief Description  | The ability to upload a desired picture to a dedicated database  |
| Actor’s |  Therapist |
| Pre Conditions | An extension for Add Topic    |
| Basic Flow | 1.Press upload dedicated button <br> 2.Chose desirable picture to be upload <br> 3.Press confirmation button <br>|
| Alternate Flow’s |  None |
| Exception Flows | 1. unsupported picture format <br> 2.limitation data size <br> 3.upload failure (networking, corrupted file)|
| Post Conditions |  Picture stored in data base successfully  |
<br>
<br>

# Use-Case 3
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Choose Topic   |
| Goal  |  Choose session topic for a desirable language disability as the main game theme|
| Brief Description  | Therapist choose topic the session will based on  |
| Actor’s |  Therapist , Data Base |
| Pre Conditions | Add Topic    |
| Basic Flow | 1.Mark desirable topic  <br> 2.Press OK button <br> |
| Alternate Flow’s |  None |
| Exception Flows | 1. Topic not marked <br> 2.Try to mark multiple topics <br>|
| Post Conditions |  Start Game  |
<br>
<br>

# Use-Case 4 - Game Session flow
## Use-Case 4.1
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  |  	Card Task   |
| Goal  |  A card will be displayed on screen |
| Brief Description  |  A card will appear on screen as a task to pass  |
| Actor’s |  Therapist, child , Data Base |
| Pre Conditions | Start Game   |
| Basic Flow | 1.Card appear on screen|
| Alternate Flow’s |  None |
| Exception Flows | 1. fail to load topic in the right game sequence|
| Post Conditions |  Card Task  |
<br>
<br>

## Use-Case 4.2
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Start Game   |
| Goal  |  Begin Therapy by Starting the Game sequence |
| Brief Description  |  Load chosen topic to game sequence , start customized game sequence  |
| Actor’s |  Therapist , Data Base |
| Pre Conditions | Choose Topic    |
| Basic Flow | 1.Card appear on screen <br>2.Right answer – go to game board <br>3.Wrong answer- try again|
| Alternate Flow’s |  None |
| Exception Flows |  1.Card not appear on screen <br>2.Right answer- don’t transfer to board screen <br>3.Wrong answer- not able to try again|
| Post Conditions |  Roll Dice  |
<br>
<br>

## Use-Case 4.3
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Roll dice |
| Goal  | To roll the dice and receive random color (out of 6)|
| Brief Description  | The ability to roll the dice in order to progress in the game |
| Actor’s | Child, Therapist |
| Precondition's | Finish task |
| Basic Flow | 1. Press ‘Roll Dice’ button <br> 2. Receive random color<br> |
| Alternate Flow’s | If the received color is ‘Red’ then surprised card task is received |
| Exception Flows | None |
| Post Conditions | Progress on the path (according to the color) |
<br>
<br>

## Use-Case 4.4
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Walk On Path |
| Goal  | Progress on the game-path |
| Brief Description  | Progress to the designated square on the path according to the received color |
| Actor’s | Child, Therapist |
| Precondition's | Roll dice |
| Basic Flow | 1. Progress on path <br> 2. Stop on designated square<br> |
| Alternate Flow’s | None |
| Exception Flows | None |
| Post Conditions | Go to color or surprise card task |
<br>
<br>

## Use-Case 4.5
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Go To Color |
| Goal  | Progress to the square with matched color |
| Brief Description  | Progress to the designated square on the path according to the received color |
| Actor’s | Child, Therapist |
| Precondition's | Roll the dice and receive a color (not ‘Red’ color) |
| Basic Flow | 1. Progress on path <br> 2. Stop on designated square with matched color<br> |
| Alternate Flow’s | None |
| Exception Flows | None |
| Post Conditions | Card task |
<br>
<br>

## Use-Case 4.6
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Surprise Card Task |
| Goal  | Achieve the task on the card |
| Brief Description  | On the card a figure is using an object. The child need to choose the same object, on the path |
| Actor’s | Child, Therapist |
| Precondition's | Roll the dice and receive ‘Red’ color |
| Basic Flow | 1. Get surprise card task <br> 2. Choose correct item on path<br>|
| Alternate Flow’s | ???? |
| Exception Flows | ???? |
| Post Conditions | Card task |
<br>
<br>

# Use-Case 5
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

# Use-Case 6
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