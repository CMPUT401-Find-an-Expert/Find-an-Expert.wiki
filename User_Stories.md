# Front-End 
## **1:** Search - need to have
* **1.01** As a user, I want my queries to be spell checked
* **1.02** As a user, I want multiword phrases handled as a single search, so concepts are grouped
* **1.03** As a user, I want to be able to search faculty names from the department of biology, chemistry or earth and atmospheric sciences only
* **1.04** As a user, I want to be able to write simple boolean queries
* **1.05** As a user, I want a search to return all relevant faculty members plus their entire keyword set
* **1.06** As a user, I want keyword sources to include orcID and researcher ID
* **1.07** as a user, I want the keywords to update as new information arrives

## **2:** Tester - need to have
* **2.01** As a tester, I want multiple keyword generations algorithms so I can evaluate them and choose the best.
* **2.02** As a tester, I want to enter a <keyword, approach> pair in bach mode, that returns the set of professors and keywords for that approach.
* **2.03** As a tester, I want to save results of batch mode tests to a file.

## **3:** Admin - need to have
* **3.01** As an admin, I want to go in and change professors information
* **3.02** As an admin, I want to go in and add newly hired professors
* **3.03** As an admin, I want the system to interface with the forum, and extract professor information.
<br/>
<br/>
---
## Search - nice to have
* As a user, I want suggested scientific terms when I search laymen terms
* As a user, I want keyword sources to include NSERC lay paragraphs, faculty web pages, department classifications and science news
* As a user, I want to see why these terms came up or which documents these terms came from
* As a user, I want to compare the professors that came up in my search
* As a user, I want facet filtering 

## Admin - nice to have
* As an admin, I want to be able to edit the keywords that are generated
* As an admin, I want to make batch changes  to professors information
* As an admin, I want to add new data sources.
<br/>
<br/>
---
# Back End User Stories (Describe functionality of different components)

## **4:** Scaper
* **4.01** As a scraper, I only want to process a subset of approved URL's
* **4.02** As a scraper, I want to recieve a URL and its data source type (OrcID, researchId), so I can extract relevant information.
* **4.03** As a scraper, I want webpages of the same data source type to have a similar format.

## **5:** Key Generator
* **5.01** As a key generator, I want recieve an object that contains title, body, URL, date, location, etc. from a professors work.
* **5.02** As a key generator, I want to be able to use multiple generating approaches.
* **5.03** AS a key generator, I want to be able to update which generation approaches in use.

## **6:** Search Engine
* **6.01** As a search engine, I want to process user queries.
* **6.02** As a search engine, I want to process batch user queries, where the user specifies which approach type and key word they want.
* **6.03** As a search engine, I want an index with keywords from the key generator.
* **6.04** As a search engine, I want to handle query expansion.

