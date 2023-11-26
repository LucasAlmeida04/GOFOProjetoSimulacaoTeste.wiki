| **User Story ID** | US #8 |
---- | ----
| **User Story Name** | Create Team |
| **Actors** | Player |
| **Description** | **As** a player. I **like** to be able create team. **So I** select team members and send mails |
| **Per condition** | The player must be register in system and he book playground |
| **Post condition** | Application send mails to player team and make team to play |
| **Acceptance Criteria** | **Given** Player can create team to play his booking time in playground. **When** he send mails to his team. **Then** system create team and book the playground that player book it. |


## Normal Scenario 

| **Actor Action** | **System Response** |
---- | ----
| 1- player view player profile |  |
| 2- player add his player to his team | 3- System Send mail to this member. |
|  | 4- System send the player replay to the team leader. |


## Exceptional Scenario

| **Actor Action** | **System Response** |
---- | ----
| 1- player view player profile | 3- System Send mail to this member. |
| 2- player add his player to his team | 3- System don’t respond replay from this player so it don’t send replay to the team leader. |

