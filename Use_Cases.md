[1. Search](#search)

[2. Admin](#admin)

[3. Scraper](#scraper)

[4. Key Generator](#key_generator)

[5. Search Engine](#search_engine)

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
| Basic Flow | <ol><li>The user enters an incorrect word. </li><li>The user starts the serach. </li><li>System shows the result of the incorrect word and prompt user to the correct words. </li><li>The user clicks on the suggested word. </li><li>System shows the result of suggested word. </li></ol> |
| Exceptions | **5.1.** If there is no result matches the corrected keyword. <br/>**5.1.1.** System displays “ No Results Found” &nbsp; |
| Tests | <li>Try search with simple English word</li> <li>Try search with misspelled word</li><li>try search with random combination of letters.</li> |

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
| Tests | <li>Try search for simple two word phrase</li><li> try search for more more than two word phrase</li> <li>try search for meaningless phrase</li> |

---

|Search 1.03|  |
|---|---|
| Use Case Name |faculty_names|
| Description |As a user, I want to be able to retrieve faculty names from the department of biology, chemistry or earth and atmospheric sciences only as a pilot test, but I want the keyword construction algorithms to be applicable to all departments. |
| Actors | User|
| Goal | System display the result that matches the faculty name. |
| Trigger |User click on the search icon |
| Preconditions | User knows the faculty name. |
| Post conditions | System display the result of faculty member. |
| Basic Flow | <ol><li>The user enters a faculty name</li><li>The user clicks on the search icon</li><li>System display all the faculty members that is in the faculty</li></ol> |
| Exceptions | 3.1 there is no faculty exsit <br/> 3.1.1 System displays “ No Results Found”&nbsp; |
| Tests | <li>Try search for biology department</li> <li>Try search for chemistry department</li> <li>try search for earth and atmospheric sciences department</li> <li>try other faculty name.</li>|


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
| Exceptions | 3.1 If there is no result that satisfy the queries. <br/> 3.1.1 System displays “ No Results Found”&nbsp; |
| Tests | <li>try search for keywords connected by "or" </li> <li>try search for  keywords connected by "and"</li> <li>try search for keywords connected by both "or" and "and" </li> <li>try search for keywords with "or" or "and" used more than once</li>|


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
| Exceptions | 3.1 If there is no result that matches the keyword <br/>3.1.1 System displays “ No Results Found” &nbsp; |
| Tests |<li>try single word keyword</li> <li>try multiple word phrase</li> <li>try boolean queries</li> |


---
|Search 1.06|  |
|---|---|
| Use Case Name |source_id|
| Description |As a Admin, I want keyword construction algorithms that incrementally consult and combine material available from these sources in order to construct the keyword set:  orcID and researcher ID pages; google scholar page; NSERC grant lay paragraphs supplied by David Turner, and on the standardized deparmental web pages for faculty members |
| Actors | Admin/User|
| Goal | System gets keyword sets from different sources |
| Trigger | when new professor is added |
| Preconditions | There is keyword source for professor |
| Post conditions | keyword set is generated |
| Basic Flow | <ol><li>System receive keyword source about the professor</li> <li>System sends keyword source to scraper</li><li>Scraper get text information from the keyword source</li><li>Scraper sends text to keyword generator</li><li>keyword generator generates keywords. </li></ol> |
| Exceptions |1.1 if there is no keyword source<br/> 1.1.1 System display message " no keyword source". <br/> 1.1.2 Ask admin to enter at least one keyword source. |
| Tests | <li>try orcID and researcher ID as keyword source</li><li>try google scholar as  keyword source</li> <li>try NSERC grant lay Paragraphs as keyword source</li><li>try standardized web pages as keyword source </li> <li>try a different page about the professor as keyword source</li>|

---
|Search 1.07|  |
|---|---|
| Use Case Name |update_keyword|
| Description |As a user, I want the keywords to update as new information arrives|
| Actors | User|
| Goal |keyword is updated when there is new information |
| Trigger | when new information is updated |
| Preconditions | there is new information to use for updating keyword  |
| Post conditions | keywords is updated   |
| Basic Flow | <ol><li>Admin adds new information to a professor</li><li>new keywords is generated by keyword generator</li><li>keyword generator sends the keyword to database</li><li>database sends index to API</li></ol> |
| Exceptions |2.1 if no new keywords is generated <br/> 2.1.1 no data will be send to database <br/> |
| Constraints | there is existing professor that has keywords.|
| Tests | <li>admin enters valid information</li> <li>admin enters invalid information</li> <li>admin enters a large amount of information</li>|

---
## Admin
|Admin 2.01|  |
|---|---|
| Use Case Name |edit_info|
| Description |As an admin, I want to go in and adjust professors keywords and not have that my information clobbered if the keyword construction algorithms are re-run on that professor. |
| Actors | Admin|
| Goal |  Professor’s  information is changed |
| Trigger | Admin clicks on the professor’s name that they want to edit. |
| Preconditions | there is new information for professor |
| Post conditions | professors information is changed |
| Basic Flow | <ol><li>System display professor page</li> <li>Admin chose a professor.</li><li>Admin enter new keyword</li><li>Admin click on the save icon</li> <li>New keyword is added to the keyword </li></ol> |
| Exceptions |  |
| Constraints | there must be at least one professor |
| Tests |<li>Admin enters multiple keywords</li>|

---


|Admin 2.02|  |
|---|---|
| Use Case Name |add_prof|
| Description | As an admin, I want to go in and add newly hired professors, with whatever information is needed for the keyword construction algorithms to run for them.|
| Actors | Admin|
| Goal | new professor is added to the system |
| Trigger | Admin clicks on add button |
| Preconditions | Admin knows information about the professor |
| Post conditions | professor is added|
| Basic Flow | <ol><li>System display professor page</li> <li>Admin clicks on add professor</li><li>System display add professor page</li><li>Admin enters the information and save</li><li>System shows the new professor in the professor page</li></ol> |
| Exceptions | 3.1 if professor already exist in the system<br/> 3.1.1 System display "Professor already exist". |
| Constraints | professor is not already in the system|
| Tests |<li>admin enters a new professor with valid information</li> <li>admin enters a new professor with invalid information</li> <li>admin enters a new professor with no information </li>|

---

|Admin 2.03|  |
|---|---|
| Use Case Name |forum_interface|
| Description |As an admin, I want the system to interface with the forum, and extract professor information.|
| Actors | Admin|
| Goal | professor information is extracted from the forum |
| Trigger |new information is available in the forum |
| Preconditions |there is forum with information|
| Post conditions | system interface with the forum and information is extracted |
| Basic Flow | <ol><li>System gets data from the forum</li><li>System evaluate the data base on its format using keyword generator.</li></ol> |
| Exceptions | 1.1 if there is no data <br/> 1.1.1 no information is extracted.  |
| Tests | <li>Test with forum that has no data</li> <li>Test with forum that has large amount of data.</li>|

---

|Admin 2.04|  |
|---|---|
| Use Case Name |keyword_algo|
| Description |As an admin, I want multiple keyword generations algorithms so I can evaluate them and choose the best.|
| Actors | Admin/Tester|
| Goal | add multiple keyword generations algorithm   |
| Trigger |Admin clicks on add algorithm |
| Preconditions | Admin have a algorithm for keyword generation |
| Post conditions | algorithm is added   |
| Basic Flow | <ol><li>System display algorithm page</li><li>Admin clicks on add algorithm </li> <li>Admin enters algorithm and save</li><li>System shows new algorithm that is added.</li></ol> |
| Exceptions | |
| Constraints | |
| Tests | N/A |

---


|Admin 2.05|  |
|---|---|
| Use Case Name |result_batch|
| Description |As an admin, I want to enter a <keyword, approach> pair in batch mode, that returns the set of professors and keywords for that approach. |
| Actors | Admin/Tester|
| Goal | System display the result for the keyword and approach pair|
| Trigger |Admin search for keyword and approach |
| Preconditions | Tester know the keyword and approach |
| Post conditions | result is displayed |
| Basic Flow | <ol><li>System display algorithm page</li><li>Test goes to Batch mode by click on “batch mode”.</li> <li>Tester enters keyword and approach in “<keyword, approach>” format</li><li>Tester click on search</li> <li>system returns the set of professor and the keywords for that approach. </li></ol> |
| Exceptions |5.1 if there is no result. <br/>5.1.1 System display “no result. Please check your keyword or approach.” |
| Constraints |System must have at least one keyword generation algorithm. |
| Tests | <li>try simple keyword such as "biology"</li> <li>try keyword that is random combination of english letter</li><li>try complex keyword </li><li>try Boolean query keyword </li>|
---


|Admin 2.06|  |
|---|---|
| Use Case Name |result_saved|
| Description |As a admin, I want to save results of batch mode tests to a file.|
| Actors | Admin/Tester|
| Goal | Get the result to a file |
| Trigger |Tester clicks save batch icon in batch mode |
| Preconditions | Tester know keywords and apporaches |
| Post conditions | Tester gets a file contains the result |
| Basic Flow | <ol><li>System display algorithm page</li><li>Test goes to Batch mode by click on “batch mode”.</li> <li>Tester enters keyword and approach in “<keyword, approach>” format</li><li>Tester click on search</li> <li>system returns the set of professor and the keywords for that approach. </li><li> Tester clicks on “save Batch” </li> <li>System display a window, Tester can enter a name for the file</li><li>Tester enter the name and click save</li> <li>file is saved </li></ol> |
| Exceptions | 5.1 if there is no result.<br/> 5.1.1 System display “no result. Please check your keyword or approach.”<br/> 6.1 if tester leave the file name empty, <br/>6.1.1. System prompts “file name cannot be empty”.   |
| Constraints | there is at least one keyword generator algorithm |
| Tests | N/A |
---











---
## Scraper
| Scraper 3.01|  |
|---|---|
| Use Case Name | Approved_URL's |
| Description | As a scraper, I only want to process a subset of approved URL's |
| Actors | Scraper, Admin |
| Goal | System gives scrapper correct URL's which have been preselected by client |
| Trigger | System is instructed to update/start data because we wanted to generate data, a new URL was found or new prof was found etc |
| Preconditions | Scrapper has a database of faculty members |
| Post conditions | System will start to scrape website |
| Basic Flow | <ol><li>Scraper is given URL's </li><li>scraper gathers information into a scrapp </li><li>Scraper stores information into a database </li></ol> |
| Exceptions | **2.1.** If there is  a bad URL the scrapper will not generate any database information<br/>|
| Related | US 2.02|
| Tests | <li>Give the scraper an invalid URL</li><li>Give the scrapper a blank webpage</li><li>Give the scrapper a huge webpage with a lot of info</li>| 

---
| Scraper 3.02|  |
|---|---|
| Use Case Name | URL_and_data_source |
| Description | As a scraper, I want to receive a URL and its data source type (OrcID, researchId), so I can extract relevant information. |
| Actors | Scraper, Admin|
| Goal | System gives scrapper URL and data type which admin has pre selected |
| Trigger | System is instructed to update/start data because we wanted to generate data, a new URL was found or new prof was found etc. |
| Preconditions | Scrapper has a database of faculty members|
| Post conditions | System will start to scrape website |
| Basic Flow | <ol><li>Scraper is given URL's and data type</li><li>scraper gathers information into a scrapp </li><li>Scraper stores information into a database </li></ol> |
| Exceptions | **2.1.** If there is  a bad URL the scrapper will not generate any database information<br/>|
| Related |US 2.02|
| Tests | <li>prove the scraper is correctly storing the data types</li>  | 
---
| Scraper 3.03|  |
|---|---|
| Use Case Name | similar_web_format |
| Description | As a scraper, I want webpages of the same data source type to have a similar format. |
| Actors | Scraper, Admin |
| Goal | System receives webpages of the same data type and they are of similar HTML format so it is easy to scrape them |
| Trigger | System is instructed to update/start data because we wanted to generate data, a new URL was found or new prof was found etc. |
| Preconditions | Scrapper has a database of faculty members |
| Post conditions | System will start to scrape website |
| Basic Flow | <ol><li>Scraper is given URL's and data type</li><li>scraper gathers information into a scrapp </li><li>Scraper stores information into a database </li></ol> |
| Exceptions | **2.1.** If there is a unsimilar format the scrapper will output garbage and we need to make something to handle that<br/> |
| Related |US 1.06|
| Tests | <li>Give webpage with same format</li><li>Give webpage with similar format</li><li>Give webpage with completely different format</li>| 



---
## Key_Generator
| Key Generator 4.01|  |
|---|---|
| Use Case Name | contains_data_types |
| Description | As a key generator, I want recieve an object that contains title, body, URL, date, location, etc. from a professors work. |
| Actors | Key Generator, Scraper|Generator all the information it needs
| Trigger | Scrapper finishing scraping a website and has returned data|
| Preconditions |  There is enough data to run the algorithm's and the data is properly formatted |
| Post conditions | N/A |
| Basic Flow | <ol><li>The key Generator gets the information </li><li>key generator starts algorithm</li></ol> |
| Exceptions | **1.1.** There isn't enough information to run the key generation |
| Related | US 1.06|
| Tests | <li>the key generator gets no information</li><li>the key generator gets a lot of information</li> | 
---
| Key Generator 4.02|  |
|---|---|
| Use Case Name | multiple_generating_approaches |
| Description | As a key generator, I want to be able to use multiple generating approaches. |
| Actors | Key Generator|
| Goal | Keyword generator will accuratly populate a database after running through a serious of keyword finding approaches |
| Trigger | Scrapper finishing scraping a website and has returned data  |
| Preconditions | There is enough data to run the algorithm's and the data is properly formatted |
| Post conditions | There is a database of keywords, their professor, the data source and the algorithm it was generated by |
| Basic Flow | <ol><li>Key generator will run multple different algorithm on all data </li><li>Key generator will populate database </li></ol> |
| Exceptions | **1.1.** There is no data |
| Related |US 2.04|
| Tests | <li>test with minimal data</li><li>Test with no data</li><li>Test with a lot of data</li>| 
---





## Search_Engine

|Search_Engine 5.01|  |
|---|---|
| Use Case Name |process_queries |
| Description |As a search engine, I want to process user queries. |
| Actors | Search Engine|
| Goal |Search engine  gets result for the queries  |
| Trigger |API send queries to search engine when user does the search|
| Preconditions | receive queries from API, must be online in order for search engine to communicate with database.|
| Post conditions | gets the result base on the queries |
| Basic Flow | <ol><li>User does the search</li><li>API receive the queries and sends it to search engine</li><li>search engine evaluate the queries and sends request to database.</li><li>database gets the request send satisfying data back to search engine</li> </ol> |
| Exceptions |3.1 if queries is invalid <br/> 3.1.1 not information is send to database, user gets no result.<br/> 4.1 if there is no satisfying data. <br/> 4.1.1 no information is sending back to search engine.  |
| Related |US 1.05 |
| Tests | <li>try process invalid query</li> <li>try process valid query</li>|

---
 

|Search_Engine 5.02|  |
|---|---|
| Use Case Name |batch_queries |
| Description | As a search engine, I want to process batch user queries, where the user specifies which approach type and key word they want. |
| Actors | Search Engine|
| Goal |search engine gets the result of specifies approach type and keyword. |
| Trigger |Admin starts batch mode search|
| Preconditions |search engine gets queries from the admin |
| Post conditions |batch queries is processed. |
| Basic Flow | <ol><li>admin goes into batch mode search</li><li>admin enters in professor name and starts the search</li><li>System display result for this professor, result are shown as <name,keyword sets, and approach method> </li></ol> |
| Exceptions | 3.1 if no professor is found. <br/> 3.1.1 display "Professor not found".|
| Related |US 1.05, 2.05 |
| Tests | <li>enter a professor that exist in the database</li> <li>enter a professor that does not exist in database</li> <li>enter multiple professor name</li>|

---


|Search_Engine 5.03|  |
|---|---|
| Use Case Name |keyword_index |
| Description |As a search engine, I want an index with keywords from the key generator. |
| Actors | Search Engine|
| Goal | search engine gets index with keywords from key generator |
| Trigger |search engine request keyword|
| Preconditions |there is keyword index in key generator.|
| Post conditions | search engine gets index |
| Basic Flow | <ol><li>key generator generates index with keywords</li><li>key generator sends index to the database</li><li>database gets request from search engine</li> <li>search engine gets index of keywords from database</li></ol> |
| Exceptions | 4.1 if no index is received from database <br/> 4.1.1 Search engine sends empty result back to API |
| Related | US 1.05|
| Tests | <li>key generator has one index</li> <li>key generator has large amount of index</li> |
---

|Search_Engine 5.04|  |
|---|---|
| Use Case Name | query_expansion|
| Description |As a search engine, I want to handle query expansion. |
| Actors | Search Engine|
| Goal |Search engine handles query expansion|
| Trigger |The user types in a layman term and we have to generalize to scientific terms|
| Preconditions | We have a database or word net that will allow us to look at other options that the user may have wanted |
| Post conditions | Search engine successfully handles query expansion |
| Basic Flow | <ol><li>User enters a layman term</li><li>Search engine presents user with things they may have wanted instead</li></ol> |
| Exceptions | **1.1.** there is no other related terms |
| Related |US 1.05 |
| Tests |<li>test with things that are spelled wrong</li><li>test buzz words</li><li>test things we have not seen before</li> |
---

| Search Engine 5.05|  |
|---|---|
| Use Case Name | change_approach |
| Description | As a search engine, I want to be able to change which approach(es) I reveal to user |
| Actors | Key Generator, Search Engine, User |
| Goal | I will get a lot of data from the key word generator but I want to control what I show to the user |
| Trigger | User does a search |
| Preconditions | There is data in the data base |
| Post conditions | The desired output is shown |
| Basic Flow | <ol><li>User enters search </li><li>Search engine filters responses</li></ol> |
| Exceptions | **2.1.** There are no responses |
| Related | US 1.05|
| Tests | <li>There is no data from those approaches listed</li><li>There is data from the approaches listed</li> | 
---
