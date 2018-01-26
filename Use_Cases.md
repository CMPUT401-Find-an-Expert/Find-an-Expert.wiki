[1. Search](#search)

[2. Admin](#adin)

## Search


|Search 1.01|  |
|---|---|
| Use Case Name | Spell_Check|
| Description | 1.01 As a user, I want my queries to be spell checked|
| Actors | User|
| Goal | System gives user correct word when user entered a wrong word.|
| Trigger | User click on the search icon. |
| Preconditions | User types in a word. |
| Post conditions | System shows the result of the correct word. |
| Basic Flow | <ol><li>The user enter a incorrect word.</li><li>The user clicks the search icon.</li><li>System prompt user to the correct words.</li><li>The user click on the suggested word.</li><li>System shows the result of suggested word.</li></ol> |
| Exceptions | &nbsp;&nbsp; |
| Constraints | |
| Related ||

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