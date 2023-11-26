| **User Story ID** | US #5 |
---- | ----
| **User Story Name** | ewallet |
| **Actors** | Player, playground owner |
| **Description** | **As** a player, playground owner. I **like** to be able to give the playground owner the money of booking. **So I** will pay the money by ewallet |
| **Per condition** | The Player has registered in the application and has reservation the playground  |
| **Post condition** | Pay the money to the playground owner  |
| **Acceptance Criteria** | **Given** Player gives the money to the playground owner by ewallet. **When** player write his id or number account and write the password. **Then** player pay the money to the playground owner |


## Normal Scenario 

| **Actor Action** | **System Response** |
---- | ----
| 1- The player write the id and the password | 2-the system check the id and the password |
| 3- -the player send the money of the booking | 4-the system check the amount of money and sent it the playground owner account |


## Exceptional Scenario

| **Actor Action** | **System Response** |
---- | ----
| 1-the player write wrong password or id | 2- The system asks enter your id and your password again |
| 3- the player send the money but not enough | 4-the system refuse the booking and asks you that you should have enough money to the booking the playground |

