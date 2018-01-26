[1. Search](#search)

[2. Admin](#adin)

## Requests


|Request #1|  |
|---|---|
| Use Case Name | RiderRequest|
| Description | As a rider, I want to request rides between two locations.|
| Actors | Rider|
| Goal | Rider is able to request a ride between two locations and are given visual indication that they have done so.|
| Trigger | User initiates a ride request. |
| Preconditions | Rider is logged in. |
| Post conditions | The user is notified that their request has been made. |
| Basic Flow | <ol><li>The user inputs a source location.</li><li>The user specifies a destination.</li><li>The user chooses to specify a fare that is different than the estimated fare.</li></ol> |
| Exceptions | &nbsp;&nbsp; 2.1 The rider specified a destination that is the same as the source location.  Prompt user to enter valid destination and continue from step 2.<br>&nbsp;&nbsp; 2.2 Either source or destination is blank. Prompt user  and return to step 1 if the source is empty or return to step 2 if the destination is empty.  <br>&nbsp;&nbsp; 3.1 The rider does not choose a fare. Prompt user that they have not entered a fare and return to step 3.  |
| Constraints | |
| Related | US 01.01.01, US 01.06.01 |

---

|Request #2|  |
|---|---|
| Use Case Name | SeeOpenRequests |
| Description | As a rider, I want to see current requests I have open. |
| Actors | Rider |
| Goal | Rider sees all current requests they have open.  |
| Trigger | Rider chooses to see their Requests from their profile |
| Preconditions | The user has requests open |
| Post conditions | The rider sees a list of zero to many of their open requests |
| Basic Flow | <ol><li>System displays list of open requests the user has.</li></ol> |
| Exceptions | &nbsp;&nbsp;1. If the user has no open requests<br>&nbsp;&nbsp;1.1. System displays message in place of list indicating no open requests |
| Constraints | Requests are user specific |
| Extends | |
| Related | US 01.02.01 |


---