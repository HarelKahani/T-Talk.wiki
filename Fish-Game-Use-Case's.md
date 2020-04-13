# Use Case 1
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Choose Category |
| Goal  | a category is chosen to start the game  |
| Brief Description  | The therapist would choose the category of objects for the current game  |
| Actor’s | Therapist, Game DB |
| Pre Conditions | N/A  |
| Basic Flow |1. The therapist will open a list of available categories 2. The therapist will choose onre of them and will continue automaticly to the ball settings screen |
| Alternate Flow’s | 1. The therapist will open a list of available categories 2. The therapist will choose specific available words of the chosen category to adjast the game dificulty |
| Exception Flows | Ajax error choosing categories - restart game and try again |
| Post Conditions | a category is chosen |

# Use Case 2
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Set Ball Settings |
| Goal  | speed and size of all balls are modified to adjust game difficulty  |
| Brief Description  | The therapist would change the speed and the size of the of the balls according to the childs dificulty level |
| Actor’s | Therapist, Game DB |
| Pre Conditions | Chosen category  |
| Basic Flow |1. The therapist will choose to adjust the speed or the size of the balls using  one of two scales (slow-fast / small-big)  2. choosing a scale will make it appear on the screen. 3. The therapist will continue to start the game |
| Alternate Flow’s | 1. The therapist will use the defoult settings and will not change them 2.The therapist will continue to start the game |
| Exception Flows | N/A |
| Post Conditions |The Category is chosen and the speed/size of the balls are set |

# Use Case 3
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Start Game |
| Goal  | Allowing child and therapist to prepare to start the game. |
| Brief Description  | Transition screen to prepare to start the game. Pressing on start button will start the game. |
| Actor’s | Therapist |
| Pre Conditions | Chosen category  |
| Basic Flow |in the screen there will be a start button. pressing on it will start the game. |
| Alternate Flow’s |N/A|
| Exception Flows | N/A |
| Post Conditions |The Category is chosen and the speed/size of the balls are set |

# Use Case 4
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Feed Fish |
| Goal  | The child will move the fish around the screen to get it to all of the right balls of the category.  |
| Brief Description  | Balls with pictuers of the category and balls with pictuers not in the category are moving freely in the screen. The fish is to be moved to the right balls |
| Actor’s | Child, Therapist |
| Pre Conditions | Game starts  |
| Basic Flow |1. All balls are moving independetly around the screen. 2. Child will move the fish twords a ball with a picture of the chosen category. 3. The fish will "eat" the ball 4. Repeat 1-3 untill all category balls are gone. 5. Transition to "View all pictures" |
| Alternate Flow’s |Ayware in 1-3 the therapist can freeze the screen to discuss verbaly the childs decision. |
| Exception Flows | If the fish "eats" the wrong ball the screen will freeze automaticly|
| Post Conditions |All category balls are eaten |


# Use Case 5
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | Feed Fish |
| Goal  | The child will move the fish around the screen to get it to all of the right balls of the category.  |
| Brief Description  | Balls with pictuers of the category and balls with pictuers not in the category are moving freely in the screen. The fish is to be moved to the right balls |
| Actor’s | Child, Therapist |
| Pre Conditions | Game starts  |
| Basic Flow |1. All balls are moving independetly around the screen. 2. Child will move the fish twords a ball with a picture of the chosen category. 3. The fish will "eat" the ball 4. Repeat 1-3 untill all category balls are gone. 5. Transition to "View all pictures" |
| Alternate Flow’s |Ayware in 1-3 the therapist can freeze the screen to discuss verbaly the childs decision. |
| Exception Flows | If the fish "eats" the wrong ball the screen will freeze automaticly|
| Post Conditions |All category balls are eaten |
