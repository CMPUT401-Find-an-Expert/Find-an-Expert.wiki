[1. Search](#search)

[2. Admin](#admin)
## Search


|Search 1.01|  |
|---|---|
| Use Case Name | Spell_Check|
| Description | As a user, I want my queries to be spell checked |
| Actors | User|
| Goal | System gives user correct word when user entered a wrong word. |
| Trigger | User click on the search icon. |
| Preconditions | User types an incorrect word |
| Post conditions | System shows the result of the correct word. |
| Basic Flow | <ol><li>The user enters an incorrect word. </li><li>The user clicks the search icon. </li><li>System shows the result of the incorrect word and prompt user to the correct words. </li><li>The user clicks on the suggested word. </li><li>System shows the result of suggested word. </li></ol> |
| Exceptions | **4.1.** if user did not click on the suggested word <br/> **4.1.1.** display the result of the word user enters.  <br/>**5.1.** If there is no result matches the corrected keyword. <br/>**5.1.1.** System displays “ No Results Found” &nbsp; |
| Constraints | |
| Related ||

---

|Search 1.02|  |
|---|---|
| Use Case Name |Multiword |
| Description | As a user, I want multiword phrases handled as a single search, so concepts are grouped|
| Actors | User |
| Goal |  System give user the result of the entire phrase instead of result of the multiple keyword |
| Trigger | User click on the search icon |
| Preconditions | User know the phase that they want to search|
| Post conditions | System display the result of the phrase |
| Basic Flow | <ol><li>The User enter multiple keywords</li><li>The User clicks on the search icon</li><li>System display the result of the phase </li></ol> |
| Exceptions | **3.1.** If there is no result matches the keyword. <br/> **3.1.1.** System displays “ No Results Found” |
| Constraints | |
| Related ||
---

|Search 1.03|  |
|---|---|
| Use Case Name |search_name|
| Description |As a user, I want to be able to search faculty names |
| Actors | User|
| Goal | System display the result that matches the name. |
| Trigger |User click on the search icon |
| Preconditions | User knows the faculty member’s name. |
| Post conditions | System display the result of faculty member. |
| Basic Flow | <ol><li>The user enters a faculty member’s name</li><li>The user clicks on the search icon</li><li>System display all the faculty members that matches the name</li></ol> |
| Exceptions | &nbsp;3.1 there is no faculty member matches the name. 3.1.1 System displays “ No Results Found”&nbsp; |
| Constraints | |
| Related ||

---
|Search 1.04|  |
|---|---|
| Use Case Name |Boolean_Queries|
| Description |As a user, I want to be able to write simple Boolean queries |
| Actors | User|
| Goal | System display the result of the Boolean queries |
| Trigger | User enter the Boolean query then clicks search icon|
| Preconditions | User knows what type combination of keywords they want to search |
| Post conditions | System display the result that satisfy the Boolean query|
| Basic Flow | <ol><li>The user enters keywords with “and” and “or” </li> <li>The User click on search icon </li> <li>System display the result that satisfy the queries </li></ol> |
| Exceptions | &nbsp;3.1 If there is no result that satisfy the queries. 3.1.1 System displays “ No Results Found”&nbsp; |
| Constraints | |
| Related ||

---
|Search 1.05|  |
|---|---|
| Use Case Name |keyword_search|
| Description | As a user, I want a search to return all relevant faculty members plus their entire keyword set|
| Actors | User|
| Goal | System display of the faculty member and the keyword set that matches the keyword |
| Trigger |User enter the keyword then click search |
| Preconditions | User knows what keyword they want to search |
| Post conditions | System display the result that matches the keyword |
| Basic Flow | <ol><li>The user enters a keyword</li><li>The user clicks on the search icon</li> <li>System display the result</li></ol> |
| Exceptions | &nbsp;3.1 If there is no result that matches the keyword 3.1.1 System displays “ No Results Found” &nbsp; |
| Constraints | |
| Related ||

---
|Search 1.06|  |
|---|---|
| Use Case Name ||
| Description |As a user, I want keyword sources to include orcID and researcher ID |
| Actors | User|
| Goal | |
| Trigger | |
| Preconditions |  |
| Post conditions |  |
| Basic Flow | <ol><li></li></ol> |
| Exceptions | &nbsp;&nbsp; |
| Constraints | |
| Related ||

---
|Search 1.07|  |
|---|---|
| Use Case Name ||
| Description |As a user, I want the keywords to update as new information arrives|
| Actors | User|
| Goal | |
| Trigger | |
| Preconditions |  |
| Post conditions |  |
| Basic Flow | <ol><li></li></ol> |
| Exceptions | &nbsp;&nbsp; |
| Constraints | |
| Related ||

---
## Admin
|Admin 2.01|  |
|---|---|
| Use Case Name ||
| Description |As an admin, I want to go in and change professors information|
| Actors | Admin|
| Goal | Admin successfully change professors’ information |
| Trigger | |
| Preconditions |  |
| Post conditions | professors information is changed |
| Basic Flow | <ol><li>Admin chose a professor.</li><li>Admin click on the edit icon.</li><li>Admin enter new information about the professor</li><li>Admin click on the save icon</li> <li>new information is saved </li></ol> |
| Exceptions | &nbsp;&nbsp; |
| Constraints | |
| Related ||

---


|Admin 2.02|  |
|---|---|
| Use Case Name ||
| Description |As an admin, I want to go in and add newly hired professors|
| Actors | Admin|
| Goal | new professor is added |
| Trigger | Admin clicks on add icon |
| Preconditions | Admin knows the name of professor and the URL |
| Post conditions | professor is added|
| Basic Flow | <ol><li></li></ol> |
| Exceptions | &nbsp;&nbsp; |
| Constraints | |
| Related ||

---



|Admin 2.03|  |
|---|---|
| Use Case Name ||
| Description |As an admin, I want the system to interface with the forum, and extract professor information.|
| Actors | Admin|
| Goal |  |
| Trigger ||
| Preconditions | |
| Post conditions |  |
| Basic Flow | <ol><li></li></ol> |
| Exceptions | &nbsp;&nbsp; |
| Constraints | |
| Related ||
---

|Admin 2.04|  |
|---|---|
| Use Case Name ||
| Description |As an admin, I want multiple keyword generations algorithms so I can evaluate them and choose the best.|
| Actors | Admin/Tester|
| Goal |  |
| Trigger | |
| Preconditions |  |
| Post conditions |  |
| Basic Flow | <ol><li></li></ol> |
| Exceptions | &nbsp;&nbsp; |
| Constraints | |
| Related ||

---


|Admin 2.05|  |
|---|---|
| Use Case Name ||
| Description |As an admin, I want to enter a <keyword, approach> pair in batch mode, that returns the set of professors and keywords for that approach. |
| Actors | Admin/Tester|
| Goal | System display the result for the keyword and approach pair|
| Trigger |tester click on search icon |
| Preconditions | Tester know the keyword and approach |
| Post conditions | result is displayed |
| Basic Flow | <ol><li>Tester enters keyword and approach in “<keyword, approach>” format</li><li>Tester click on search</li> <li>system returns the set of professor and the keywords for that approach. </li></ol> |
| Exceptions | &nbsp;&nbsp; |
| Constraints | |
| Related ||

---


|Admin 2.06|  |
|---|---|
| Use Case Name |result_saved|
| Description |As a admin, I want to save results of batch mode tests to a file.|
| Actors | Admin/Tester|
| Goal | Get the result to a file |
| Trigger |tester search for keyword |
| Preconditions | |
| Post conditions | Test get a file contains the result |
| Basic Flow | <ol><li></li></ol> |
| Exceptions | &nbsp;&nbsp; |
| Constraints | |
| Related ||
---


