![](https://github.com/HarelKahani/T-Talk/blob/master/UC_img/The_Fish.png?raw=true)

# Use Case 1
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  |**Choose Category** |
| Goal  | a category is chosen to start the game  |
| Brief Description  | The therapist would choose the category of objects for the current game  |
| Actor’s | Therapist, Game DB |
| Pre Conditions | N/A  |
| Basic Flow |1. The therapist will open a list of available categories 2. The therapist will choose one of them and will continue automatically to the ball settings screen |
| Alternate Flow’s | 1. The therapist will open a list of available categories 2. The therapist will choose specific available words of the chosen category to adjust the game difficulty |
| Exception Flows | Ajax error choosing categories - restart game and try again |
| Post Conditions | a category is chosen |

# Use Case 2
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  |**Set Ball Settings** |
| Goal  | speed and size of all balls are modified to adjust game difficulty  |
| Brief Description  | The therapist would change the speed and the size of the of the balls according to the child difficulty level |
| Actor’s | Therapist, Game DB |
| Pre Conditions | Chosen category  |
| Basic Flow |1. The therapist will choose to adjust the speed or the size of the balls using one of two scales (slow-fast / small-big) 2. Choosing a scale will make it appear on the screen. 3. The therapist will continue to start the game |
| Alternate Flow’s | 1. The therapist will use the default settings and will not change them 2.The therapist will continue to start the game |
| Exception Flows | N/A |
| Post Conditions |The Category is chosen and the speed/size of the balls are set |

# Use Case 3
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  |**Start Game** |
| Goal  | Allowing child and therapist to prepare to start the game. |
| Brief Description  | Transition screen to prepare to start the game. Pressing on start button will start the game. |
| Actor’s | Therapist, Game DB |
| Pre-Conditions | Chosen category  |
| Basic Flow |in the screen there will be a start button. Pressing on it will start the game. |
| Alternate Flow’s |N/A|
| Exception Flows | N/A |
| Post Conditions |The Category is chosen and the speed/size of the balls are set |

# Use Case 4
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | **Feed Fish**|
| Goal  | The child will move the fish around the screen to get it to all of the right balls of the category.  |
| Brief Description  | Balls with pictures of the category and balls with pictures not in the category are moving freely in the screen. The fish is to be moved to the right balls |
| Actor’s | Child, Therapist, Game DB |
| Pre Conditions | Game starts  |
| Basic Flow |1. All balls are moving independently around the screen. 2. Child will move the fish towards a ball with a picture of the chosen category. 3. The fish will "eat" the ball 4. Repeat 1-3 until all category balls are gone. 5. Transition to "View all pictures" |
| Alternate Flow’s |Anywhere in 1-3 the therapist can freeze the screen to discuss verbally the child decision. |
| Exception Flows | If the fish "eats" the wrong ball the screen will freeze automatically|
| Post Conditions |All category balls are eaten |


# Use Case 5
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | **View All Pictures**|
| Goal  | Full verbal discussion of the session while viewing all pictures |
| Brief Description  |All pictures will be shown on the screen. The child and therapist can both choose a picture to discuss|
| Actor’s | Child, Therapist, Game DB |
| Pre Conditions | All category balls are gone  |
| Basic Flow |1.All pictures are organized on the screen. 2. Therapist or child can press on the picture to enlarge it and talk about it. 3. Continue to game review |
| Alternate Flow’s | N/A |
| Exception Flows | N/A |
| Post Conditions | N/A |

# Use Case 6
| Subject  | Description |
| ------------- | ------------- |
| Scenario Name  | **Game Review**|
| Goal  | Documentation and notes of the session for future purposes |
| Brief Description  | A screen containing the current came statistics like average time between "feedings", With a place to add notes on the session by the therapist. This data will be saved in the game server|
| Actor’s | Therapist, Game DB |
| Pre Conditions |Game is finished|
| Basic Flow |1.Therapist will write down notes of the session in the designated place. 2. Save the data on server. 3. Send data by mail (optional) 4. Go to "choose category" for a new game or close. |
| Alternate Flow’s |If for some reason the therapist don't want the data to be saved, they can choose to continue without saving to choose category or close|
| Exception Flows | N/A |
| Post Conditions |None |


