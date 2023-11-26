## Functional Requirements
1. Registration for the users: add his name, id, password, e-mail, phone number and default location.
2. Registration for the playground: its name, location, size, available hours, price per hour, cancellation period.
3. Administrator checking the entered data for the approval to the playground so players start booking it.
4. Suspending the playground, if the owner does some fraudulent activities like double booking or if the playground gets a lot of complaints from the players.
5. Administrator can Re-activating the playground again or delete it completely.
6. Reporting the playground if the players faced any problem in it.
7. eWallet: allow players to pay for the bookings, allow ground owners collect their money, allows players to add money to their eWallet and ground owners to take the money from it, Any user can check the money in his eWallet or transfer some of it to another eWallet.
8. Playground owner setting and changing the hours available for booking for the playground.
9. Player setting up the booking process: Checking available grounds and time slots, Selecting the free time slot(s)
10. Calculating the total price, Paying the amount from his eWallet to the eWallet of the owner
11. Player Can Search for the playgrounds using specific location on specific dates and filter filter them by the hours and date he selects.
12. Administrator Updating the status of the booked slot(s) so no one else can book
13. Player send invitation to his team members via email
14. Player create a team: enter individual names (other players) and emails
15. Player cancel a booking (within the cancellation period).


## Non Functional Requirements
|  | Details |
---- | ----
| Performance | registration process will take from 3 to 4 ms creating team process and choosing team will take from 2.5ms to 3.2ms |
| Security | We will use Aman as an external service to connect the eWallets of the players and the playground owners. |
| Accessibility | Anyone could access the application and register as a player or an playground owner if he reached the specified data of the registration |
| Usability | The system doesn't scope on a specific level of community or specific degree of education but anyone can use it |
| Scalability | System should be able to support up to 500 simultaneous players and playgrounds owner. |
| Reliability | System will send verification mail In order to verify the validity of the information. |
| Portability | The Design will be responsive so the portability will be easy from any device. |