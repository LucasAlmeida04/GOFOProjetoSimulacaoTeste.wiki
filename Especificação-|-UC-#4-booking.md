| **User Story ID** | US #4 |
---- | ----
| **User Story Name** | booking |
| **Actors** | Player |
| **Description** | **As** a player. I **like** to be able to the playground booking. **So I** will choose the available playground and the free time slot that is free on the system and status is available, and will invite my team by email. |
| **Per condition** | After the Player has registered  |
| **Post condition** | The system confirms the booking and the player will give to playground owner the money by ewallet |
| **Acceptance Criteria** | **Given** Player do the playground booking. **When** player choose the available playground that found it on the system and the free time slots and choose how many hours he wants, also sent invitation to his team who will play with him. **Then** the application will book the playground  |


## Normal Scenario 

| **Actor Action** | **System Response** |
---- | ----
| 1- The player choose the available playground | 2-the system check the playground if it is available |
| 3- -the player choose the free time slot | 4-the system check the playground if it is available at this time slot. |
| 4 –the player invite his team by emails | 4-the system will send email to them and details about the playground and the time slot |


## Exceptional Scenario

| **Actor Action** | **System Response** |
---- | ----
| 1-the player choose unavailable playground | 2- The system refuse to book the playground and offer another one |
| 3- the player invite his team by wrong email  | 4-the system refuse to invite because the wrong email |

