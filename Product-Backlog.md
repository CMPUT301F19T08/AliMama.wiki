## Quick Access
[![#f03c15](https://placehold.it/15/f03c15/000000?text=+) MoodEvent Model Class](#MoodEvent-Model-Class): US 01.01.01; 02.01.01; 02.02.01; 02.03.01; 06.01.01

[![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Participant Login/Signup Screen](#Participant-LoginSignup-Screen): US 03.01.01

[![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Add/View/Edit MoodEvent Screen](#AddViewEdit-MoodEvent-Screen): US 01.02.01; 01.03.01; 01.04.01

[![#c5f015](https://placehold.it/15/c5f015/000000?text=+) MoodEvent History Screen](#MoodEvent-History-Screen) : US 01.05.01; 04.01.01; 04.02.01; 05.03.01

[![#c5f015](https://placehold.it/15/c5f015/000000?text=+) Add Friends & View Pending Friend Requests Screen](#add-friends--view-pending-friend-requests-screen): US 05.01.01; 05.02.01

[![#c5f015](https://placehold.it/15/c5f015/000000?text=+) Map View Of MoodEvent History Screen](#Map-View-Of-MoodEvent-History-Screen): US 06.02.01; 06.03.01

[![#c5f015](https://placehold.it/15/c5f015/000000?text=+) Home Screen](#Home-Screen)

## MoodEvent Model Class

| User Story | Requirement | Rationale | Size | Risk | Done |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 02.03.01 | To specify the social situation for a mood event to be one of: alone, with one other person, with two to several people, or with a crowd | Users are able to record their social situation when they think their emotional status is related to their social situation | 1 | Low | ✓ |
| 02.01.01 | To express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words) | Users are able to record the reason why they are in the emotional status they recorded when they think it's necessary to explain | 1 | Low | ✓ |
| 02.02.01 | To express the reason why for a mood event using a photograph | Users are able to take a picture of themselves or the environment that may affect their emotional status | 1 | Low | ✓ |
| 06.01.01 | To optionally attach my current location to a mood event | Users are able to record the address since their emotional status may be affected by the environment | 1 | Low | ✓ |
| 01.01.01 | To add a mood event to my mood history, each event with the current date and time, a required emotional state, optional reason, and optional social situation | It's convenient for users to record all information they need in one event/one page | 1 | Low | ✓ |

### Other Important Information
- **Requires a MoodEvent Model class**; The required instance variables of the class are as follows: 
- date (Date) not null, 
- emotionalState (String) not null, 
- reasonInText (String <= 20 Characters) nullable, 
- pathToPhoto (String) nullable, 
- socialSituation (String : "alone", "with one other person", "with two to several ppl", "with a crowd") nullable, 
- locationOfMoodEvent (Geolocation, retrieve from GPS) nullable.

- Requires encapsulation to ensure data integrity; getters and setters of instance variables should be implemented.

## Participant Login/Signup Screen

| User Story | Requirement | Rationale | Size | Risk | Done |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 03.01.01 | A profile with a unique username; requires an **Android Activity and its corresponding layout xml** which serves two purposes: as an login screen; as a new participant signup screen| Users can search or communicate with other users. It's not easy for users to do that if duplicate usernames exist| 3 | medium | ✓ |

#### Other Important Information
- the layout should contains the following Widgets:
- An Image View displaying Logo (Project Name)
- An Edit Text view for Username 
- An Edit Text view for password
- a button with Text "Sign Up" and a button with Text "Log In"
- After pressing Login Button and detected that the participant entered the wrong password, text should be displayed under password Edit Text in red that says "Invalid password, please try again".
- After pressing Login Button and detected that participant entered username that doesn't exist, text should be displayed under username Edit Text in red that saying "Invalid username, please try again".
- After pressing Signup Button and detected that the username that the participant entered already exists, the text should be displayed under username Edit Text in red saying "Username already exists, please try another username".
- If Participant successfully logged in or signed up, should direct participant to Home Screen. 

## Add/View/Edit MoodEvent Screen

| User Story | Requirement | Rationale | Size | Risk | Done |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 01.02.01 | consistent emoticons and colors to depict and distinguish the emotional states in any view| It's convenient for users to differentiate mood events and search mood events by emoticons  | 1 | low | ✓ |
| 01.03.01 | to view a given mood event and all its available details | Users may want to view the details of a mood event they've recorded before | 1 | low | ✓ |
| 01.04.01 | to edit the details of a given mood event of the user | Users may want to change the details of a mood event they've recorded before| 1 | low | ✓ |

### Other Important Information 
- Requires an **Android Activity and its corresponding layout xml**.
- The activity and the layout serves two purposes: to Allow participant Add a new MoodEvent and Edit an existing MoodEvent. 

#### Layout Design
- The layout file should contain views as follows: 
- Edit Text for date and its prompt 
- a list of emoticons for emotionalState and its prompt 
- Edit Text for reasonInText and its prompt 
- an embedded camera view to allow the participant takes a photo to explain the reason for the mood event.
- a dropdown list for socialSituation; Values of the dropdown are: "alone", "with one other person", "with two to several ppl", "with a crowd".
- A CheckBox, when checked, retrieve geolocation where the MoodEvent takes place from GPS.
- An Embedded Map view that pinpoints the current location on Map.
- A Button, when participant is adding a new MoodEvent, has the text "Add"; When the participant is editing an existing mood event, has the text "Update".
- Requires implementations that assists the participant in proper data entry. For example, use appropriate user interface controls to enforce particular data types and avoid illegal values.
- After pressing the "Add/ Update" button, the participant should be directed back to MoodEvent History Screen. 

## MoodEvent History Screen

| User Story | Requirement | Rationale | Size | Risk | Done |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 01.05.01 | to delete a given mood event | Users may want to delete a mood event they've recorded before | 1 | low | ✓ |
| 05.03.01 | to view as a list the most recent mood events (**the most recent 1 mood event**) of the other participants, sorted by date and time, in reverse chronological order | Without a friend mood event history list, users can't view their friends' mood event. That'll make add friends function useless. Sorting in reverse chronological order helps user to view and to organize their mood event | 2 | medium | ✓ |
| 04.01.01 | to view as a list mood history, sorted by date and time, in reverse chronological order | Without a  mood event history list, users can't view their mood events. If users couldn't view their mood events, it'll be meaningless to record a mood event. Sorting in reverse chronological order helps user to view and to organize their mood event | 1 | low | ✓ |
| 04.02.01 | to filter mood history list to show only mood events with a particular emotional state | It's convenient for users to differentiate mood events and search mood events by emoticons  | 1 | low | ✓ |

### Other Important Information
- Requires an **Android Activity and its corresponding layout xml** which serves two purposes: Display Mood History of the Participant; Display Mood History of the Participants that the current participant follow. 
#### Layout Design
- The layout should be in a tabbed layout with the following two tabs:
- **First tab** should contain a Recycler view which is used to display the MoodEvent history of the current participant. 
- A search bar above the Recycler View so that when a participant enters, only the MoodEvent with emotionalState value same as the participant's inputs are left on the screen. 
- A Floating Action button below the Recycler View which serves as an "Add MoodEvent" Button, when pressed, directs the participant to Add/View/Edit MoodEvent Screen. 
- Requires a Recycler View list item xml which displays minimum information(date, time, emotionalState.) of a MoodEvent, An edit button, when pressed redirects the current participant to  Add/View/Edit MoodEvent Screen. Also a delete button, when pressed deletes the MoodEvent from the current participant's MoodEvent history
- **Second tab** should contain a Recycler View which is used to display MoodEvent history of the Friends of the current participant in read-only mode. 
- Requires a Recycler View list item xml which displays minimum information(date, time, emotionalState.) of a MoodEvent.


## Add Friends & View Pending Friend Requests Screen

| User Story | Requirement | Rationale | Size | Risk | Done |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 05.01.01 | to ask another participant to follow their most recent mood event | User can view other's mood event while protecting other users' privacy (must have permission to view) | 2 | medium | ✓ |
| 05.02.01 | to grant another participant permission to follow the user's most recent mood event | Others can view user's mood event while protecting users' privacy (must have permission to view)  | 2 | medium | ✓ |

### Other Important Information
- Requires an **Android Activity and its corresponding layout xml** that serves two purposes: display a list of pending friend requests; display a list of participants open to follow. 
#### Layout Design 
- the layout xml should contain a tabbed layout that contains three tabs: view existing friends tab, approving friend requests tab and view list of participants to follow tab. Should allow participants to switch among the three. 
- Recycler View should be implemented in each Tab. 
- Recycler View list item layout xml should be implemented for each Recycler View.
- Specifically, for the Recycler View that displays a list of participants to follow, the list item should contain the participant's username and a button when pressed, sends a friend request to the participant.
- for the Recycler View that displays existing friends of a participant, the list item should contain the participant's username.
- for the Recycler View that displays pending friends request, the list item should contain the participant's username and a button, when pressed, grant access of most recent MoodEvent to the participant. 

## Map View Of MoodEvent History Screen

| User Story | Requirement | Rationale | Size | Risk | Done |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 06.02.01 |to see a map of the mood events (showing their emotional states) from mood history list (that have locations) | Users can have a quick view of mood event and the place of occurrence  | 3 | high | ✓ |
| 06.03.01 | to see a map of the mood events (showing their emotional states and the username) from the user's mood following list (that have locations) | Users can have a quick view of their friend's mood event and the place of occurrence  | 3 | high | ✓ |

### Other Important Information 
- Requires an **Android Activity and its corresponding layout xml** that serves two purposes: 
display participant's own mood event on map; display the mood events from the participant's mood following list

#### Layout Design 
- the layout xml should be in Tabbed Layout with two tabs. The first tab should contain a Map View that displays participant's own MoodEvent on map by showing emotional state of every MoodEvent. 
- tA second tab should contain a Map View that displays MoodEvents from the following list by showing username and emotional state. 
- ta button at the bottom left corner which when pressed, directs the participant to Home Screen.



## Home Screen

### Other Important Information
- Requires an **Activity and its corresponding layout xml** which serves as a Home screen (portal) to all other functionalities.
#### Layout Design
- the layout should be in constraint layout which contains several buttons as follows:
- should contain a Button that when clicked, go To Add Friends & View Pending Friend Requests Screen
- should contain a Button that when clicked, Go To Map View Of MoodEvent History Screen
- should contain a Button that when clicked, Go To MoodEvent History Screen
- should contain a Button that when clicked, Log out the current Participant and return to the Participant Login/ Signup Screen 