# Front-End 
## **1:** Search - need to have
* **1.01** As a user, I want my queries to be spell checked
* **1.02** As a user, I want multiword phrases handled as a single search, matching the phrase in its entirety, so concepts are grouped
* **1.03** As a user, I want to be able to retrieve faculty names from the department of biology, chemistry or earth and atmospheric sciences but I want the keyword construction algorithms to be applicable to all departments.
* **1.04** As a user, I want to be able to write simple boolean queries with one boolean operator
* **1.05** As a user, I want a search to return all relevant faculty members plus their entire keyword set
* **1.06** As a user, I want keyword construction algorithms that incrementally consult and combine text available from these sources in order to construct the keyword set:   orcID and researcher ID pages; google scholar page; NSERC grant lay paragraphs supplied by David Turner, and on the standardized departmental web pages for faculty members
* **1.07** as a user, I want the keywords to update in the database as new information arrives

## **2:** Admin - need to have
* **2.01** As an admin, I want to be able to adjust professors keywords and not have that my information overwritten if the keyword construction algorithms are re-run on that professor. 
* **2.02** As an admin, I want to go in and add newly hired professors, with whatever information is needed for the keyword construction algorithms to run for them.
* **2.03** As an admin, I want the system to interface with the forum, and extract professor information.
* **2.04** As an admin, I want multiple keyword generations algorithms that are run separately so I can evaluate them and choose the best.
* **2.05** As an admin, I want to enter a <keyword, keyword generations algorithm> pair in batch mode, that returns the set of professors and keywords for that keyword generations algorithms.
* **2.06** As an admin, I want to save results of batch mode tests to a json file.

---
## Search - nice to have
* **1.08** As a user, I want suggested scientific terms when I search laymen terms or  suggested alternative terms if the terms I used return a null set. 
* **1.09** As a user, I want keyword sources to include science news.
* **1.10** As a user, I want to see why these terms came up or which documents these terms came from
* **1.11** As a user, I want to compare the professors that came up in my search
* **1.12** As a user, I want facet filtering 

## Admin - nice to have
* **2.07** As an admin, I want to be able to edit the keywords that are generated
* **2.08** As an admin, I want to make batch changes  to professors information
* **2.09** As an admin, I want to add new data sources.

---
# Back End User Stories (Describe functionality of different components)

## **3:** Scraper
* **3.01** As a scraper, I only want to process a set of approved URL's
* **3.02** As a scraper, I want to receive a URL and its data source type (OrcID, researchId), so I can extract relevant information.
* **3.03** As a scraper, I want to be presented with webpages of the same data source type that have a similar format.

## **4:** Key Generator
* **4.01** As a key generator, I want receive an object that contains title, body, URL, date, location, etc. from a scraped webpage.
* **4.02** As a key generator, I want to be able to use multiple generating approaches to generate keywords.

## **5:** Search Engine
* **5.01** As a search engine, I want to process user queries.
* **5.02** As a search engine, I want to process batch user queries, where the user specifies which approach type and key word they want.
* **5.03** As a search engine, I want an index to be presented at run-time with keywords from the key generator.
* **5.04** As a search engine, I want to handle query expansion.
* **5.05** As a search engine, I want to be able to change which approach(es) I reveal to users in batch mode


