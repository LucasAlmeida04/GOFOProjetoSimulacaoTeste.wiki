| **User Story ID** | US #3 |
---- | ----
| **User Story Name** | Cancel booking |
| **Actors** | Player |
| **Description** | **As** a player. I **like** to be able to cancelling the playground booking. **So I** will ask to cancel the playground booking, but must be within the cancellation period |
| **Per condition** | The player booking playground in system |
| **Post condition** | The application should be cancel the booking and update this slot to be free in system |
| **Acceptance Criteria** | **Given** Player can do cancel booking page and destroy it or cancel his team favorite. **When** he press of cancel the booking button. **Then** the system will remove the booking and make this slot is available again |



## Normal Scenario 

| **Actor Action** | **System Response** |
---- | ----
| 1- The player asks cancel his booking | 2-system allow the player or owner of playground to edit his profile |
| 3- the player or owner of playground, edit his info  | 4- the system change them profile with new data |
| 4– after the player have changed in his profile and system approval | 4- the system change the status of playground to available |


## Exceptional Scenario

| **Actor Action** | **System Response** |
---- | ----
| 1- player asks cancel his booking  | 2- the system search if the period is finished the system cannot cancel or update. |