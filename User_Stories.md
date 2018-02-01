# Front-End 
## **1:** Search - need to have
* **1.01** As a user, I want my queries to be spell checked
* **1.02** As a user, I want multiword phrases handled as a single search, so concepts are grouped
* **1.03** As a user, I want to be able to retrieve faculty names from the department of biology, chemistry or earth and atmospheric sciences only as a pilot test, but I want the keyword construction algorithms to be applicable to all departments.
* **1.04** As a user, I want to be able to write simple boolean queries
* **1.05** As a user, I want a search to return all relevant faculty members plus their entire keyword set
* **1.06** As a user, I want keyword construction algorithms that incrementally consult and combine material available from these sources in order to construct the keyword set:   orcID and researcher ID pages; google scholar page; NSERC grant lay paragraphs supplied by David Turner, and on the standardized departmental web pages for faculty members
* **1.07** as a user, I want the keywords to update as new information arrives

## **2:** Admin - need to have
* **2.01** As an admin, I want to go in and adjust professors keywords and not have that my information clobbered if the keyword construction algorithms are re-run on that professor. 
* **2.02** As an admin, I want to go in and add newly hired professors, with whatever information is needed for the keyword construction algorithms to run for them.
* **2.03** As an admin, I want the system to interface with the forum, and extract professor information.
* **2.04** As an admin, I want multiple keyword generations algorithms so I can evaluate them and choose the best.
* **2.05** As an admin, I want to enter a <keyword, approach> pair in batch mode, that returns the set of professors and keywords for that approach.
* **2.06** As an admin, I want to save results of batch mode tests to a file.

---
## Search - nice to have
* As a user, I want suggested scientific terms when I search laymen terms or  suggested alternative terms if the terms I used return a null set. 
* As a user, I want keyword sources to include science news.
* As a user, I want to see why these terms came up or which documents these terms came from
* As a user, I want to compare the professors that came up in my search
* As a user, I want facet filtering 

## Admin - nice to have
* As an admin, I want to be able to edit the keywords that are generated
* As an admin, I want to make batch changes  to professors information
* As an admin, I want to add new data sources.

---
# Back End User Stories (Describe functionality of different components)

## **3:** Scraper
* **3.01** As a scraper, I only want to process a subset of approved URL's
* **3.02** As a scraper, I want to receive a URL and its data source type (OrcID, researchId), so I can extract relevant information.
* **3.03** As a scraper, I want webpages of the same data source type to have a similar format.

## **4:** Key Generator
* **4.01** As a key generator, I want recieve an object that contains title, body, URL, date, location, etc. from a professors work.
* **4.02** As a key generator, I want to be able to use multiple generating approaches.

## **5:** Search Engine
* **5.01** As a search engine, I want to process user queries.
* **5.02** As a search engine, I want to process batch user queries, where the user specifies which approach type and key word they want.
* **5.03** As a search engine, I want an index with keywords from the key generator.
* **5.04** As a search engine, I want to handle query expansion.
* **5.05** As a search engine, I want to be able to change which approach(es) I reveal to user


