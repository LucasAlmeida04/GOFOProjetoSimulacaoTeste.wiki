| **User Story ID** | US #2 |
---- | ----
| **User Story Name** | Registration for the playground |
| **Actors** | playground owner |
| **Description** | **As** a playground owner. I **like** to be able to enter my playground information’s to add my playground in application. **So I** will add my playground information’s like name, its location, its size, the available hours, the price per hour and the cancellation period |
| **Per condition** | Playground information’s |
| **Post condition** | Playground information page |
| **Acceptance Criteria** | **Given** playground owner on the create playground page. **When** he fill in the “location” and “available hours” and “price per hour” and another fields and he click the Send request to admin button. **Then** the system will send request to admin and create playground |


## Normal Scenario 

| **Actor Action** | **System Response** |
---- | ----
| 1- Enter the location   | 2- system save the data until the verification |
| 3- Enter the size  | 4- system save the data until the verification |
| 5- Enter the available hours  | 6- system save the data until the verification |
| 7- Enter the price per hour | 8- system save the data until the verification |
| 9- Enter the cancellation period | 10- system save the data until the verification |
| 11- click send request to admin  | 11- system save the data and create playground |


## Exceptional Scenario

| **Actor Action** | **System Response** |
---- | ----
| 1- user don’t enter one filed from inputs fields  | 2- The system send message please enter this field. |