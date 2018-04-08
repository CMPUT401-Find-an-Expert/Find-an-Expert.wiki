**Batch Keywords**
----
  Fetches all Keyword objects from Elasticsearch and returns them, in unsorted order.

* **URL**
  `/batch`

* **Method:** `GET`
  
*  **URL Params** `None`

* **Data Params** `None`

* **Success Response:**

  * **Code:** 200 <br />
    ```json
    {
      "data": [
          {
              "datasource": "ResearchIdAbstract",
              "faculty_id": 370,
              "keywords": null,
              "approach_id": 3
          },
          {
              "datasource": "ResearchIdAbstract",
              "faculty_id": 379,
              "keywords": [
                  "cell surface modification",
                  "allowing rapid conversion",
                  "integron genes show",
                  "integron gene pool",
                  "functional predictions",
                  "secondary metabolism",
                  "predation defense",
                  "recombinogenic activity",
                  "directly stimulated",
                  "environmental stresses",
                  "local emergence",
                  "subsequent dispersal"
              ],
              "approach_id": 1
          }
      ]
    }
    ```
 
* **Error Response:**

  * **Code:** 500 INTERNAL ERROR <br />

* **Sample Call:**

  `curl -XGET localhost:8901/batch`

---

**Batch Search**
----
  Batch search that allows you to run a query, and return the results as a file for inspection.

* **URL** `/batch/search`

* **Method:** `GET`
  
*  **URL Params**

   **Required:**

   `query=[string]`

   `approach=[integer]`

* **Data Params** `None`

* **Success Response:**
  
  On success, a file will be downloaded that contains the results of the query. Keyword results are filtered based on the approach id given in URL parameter. Only keyword objects with a matching id will be included in the results.

  * **Code:** 200 <br />
 
* **Error Response:**

  Will produce an error in 2 situations. If one of the requred parameters is missing, or if the query is not in a valid syntax. Boolean operators AND, OR must be capitalized, multiword queries must be encapsulated in quotations. ie `"geological processes" OR storms`.

  * **Code:** 400 BAD REQUEST <br />


* **Sample Call:**

  `curl -XGET localhost:8901/batch/search?query="geological processes" OR storms&approach=3`

* **Notes:**

  This endpoint is used to satisfy the use case where we want to evaluate the results of which professors are given a keyword by a certain approach.

---

**Document List**
----
  Allows the access of the documents that we have scraped. This includes titles, nserc grants, abstracts, etc.

* **URL** `/documents`

* **Method:** `GET`
  
*  **URL Params**

   **Optional:**
 
   `id=[integer]`

   * Faculty ID whose documents should be returned. If none is specified, all faculty members documents will be returned.

   `source=[alphanumeric]`

   * The datasource of the documents to be returned. For example: nserc, GoogleScholar, ResearchIdAbstract, profile. If none is specified, all document types are returned.

   `page=[integer] : default=0`

   * Allows for pagination of the results. Can request a page of results.

   `results=[integer] : default=20`

   * The number of results to return.

* **Data Params** `None`

* **Success Response:**
  
  * **Code:** 200 <br />
    ```json
    {
      "pagination": {
          "has_previous": true,
          "has_next": true,
          "previous_page": 9,
          "current_page": 10,
          "next_page": 11
      },
      "data": [
          {
              "source": "GoogleScholar",
              "date": "2018-04-06T04:27:56.311068",
              "text": "Nitrifier genomics and evolution of the nitrogen cycle",
              "faculty_id": "337"
          },
          {
              "source": "GoogleScholar",
              "date": "2018-04-06T04:27:56.327682",
              "text": "Nitrous oxide production by lithotrophic ammonia-oxidizing bacteria and implications for engineered nitrogen-removal systems",
              "faculty_id": "337"
          }
      ]
    }
    ```

* **Sample Call:**

  `curl -XGET localhost:8901/documents?page=5`

---

**Get Faculty**
----
  Access a faculty member in the database.

* **URL** `/faculty/<id: integer>`

* **Method:** `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

   * The faculty member to be fetched from the database.


* **Success Response:**

  * **Code:** 200 <br />
  * **TODO:** Fill in JSON response
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Reason:** The given faculty id was not found.

* **Sample Call:**

  `curl -XGET localhost:8901/faculty/379`

* **Notes:**

  Currently returns an HTML page with some of the details about that prof. Should be returning JSON.

---
</br>

**Faculty List**
----
  Get all faculty members from the database, using pagination.

* **URL** `/faculty`

* **Method:** `GET`
  
*  **URL Params**

   **Optional:**
 
   `page=[integer] : default=0`

   * Allows for pagination of the results. Can request a page of results.

   `results=[integer] : default=20`

   * The number of results to return.

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    ```json
      {
        "pagination": {
            "has_previous": true,
            "has_next": true,
            "previous_page": 2,
            "current_page": 3,
            "next_page": 4
        },
        "data": [
            {
                "faculty_id": 22,
                "name": "Allen.Shostak",
                "full_name": "Shostak, Allen",
                "email": "ashostak@ualberta.ca",
                "department": "Biological Sciences",
                "google_scholar": "",
                "orc_id": "http://orcid.org/0000-0002-6290-6428",
                "sciverse_id": "",
                "research_id": "http://www.researcherid.com/rid/A-3753-2014"
            },
            {
                "faculty_id": 190,
                "name": "Jeremy.Richards",
                "full_name": "Richards, Jeremy",
                "email": "jr6@ualberta.ca",
                "department": "Earth And Atmospheric Sciences",
                "google_scholar": "https://scholar.google.ca/citations?hl=en&",
                "orc_id": "",
                "sciverse_id": "",
                "research_id": null
            }
        ]
      }
      ```

* **Sample Call:**

  `curl -XGET localhost:8901/faculty?page=3&results=50`

---

**Create Faculty**
----
  HTTP request for creating faculty members in the database. Any members in the json that are already in the database will be overwritten. This method also kicks off an initial page scrape and keyword generation of faculty members created.

* **URL** `/faculty`

* **Method:** `POST`
  
*  **URL Params** `None`

* **Data Params**

  Body should be of `Content-Type: application/json`. If not, it will return an error code. 

  Example:

  ```json
  {
    "data": [
      {
          "id": "370",
          "name": "William.Allison",
          "fullName": "Allison, William (Ted)",
          "email": "wtalliso@ualberta.ca",
          "googleScholarId": "",
          "sciverseId": "",
          "orcId": "",
          "department": "Biological Sciences",
      }
    ]
  }
  ```

* **Success Response:** `HTTP 200` <br />
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST<br />
    **Reason:** Data is not in json format.

  * **Code:** 413 PAYLOAD TOO LARGE <br />
    **Reason:** The JSON payload is greater than 16MB

* **Sample Call:**

* **Notes:**

---

**Create NSERC Grant**
----
  NSERC grants must be submitted seperately, as they come from the Government of Canada's website. This endpoint allows you to submit new NSERC grants which will be created as a document with source 'nserc.

* **URL** `/grants`

* **Method:** `POST`
  
*  **URL Params** `None`

* **Data Params**

  Body should be of `Content-Type: application/json`. New objects should be in a list under the "data" field.

  Example:

  ```json
  {
    "data": [
      {
        "faculty_name": "Anzinger, Harrison",
        "university": "University of Alberta",
        "title": "Mechanisms for antibody affinity maturation in fishes",
        "summary": "No summary - Aucun sommaire"
      }
    ]
  }
  ```

* **Success Response:**
  
  Indicates successful creation of a new grant document.

  * **Code:** 200 <br />
 
* **Error Response:**

  <_Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be liste d here. It might seem repetitive, but it helps prevent assumptions from being made where they should be._>

  * **Code:** 400 BAD REQUEST <br />
    **Reason:** Content is not of type JSON.

  * **Code:** 413 PAYLOAD TOO LARGE <br />
    **Reason:** Payload is greater than 16MB

* **Sample Call:**

  ```json
  curl -XPOST localhost:8901 \
    -H "Content-Type: application/json" \
    -d '{
          "data": [
            {
              "faculty_name": "Anzinger, Harrison",
              "university": "University of Alberta",
              "title": "Mechanisms for antibody affinity maturation in fishes",
              "summary": "No summary - Aucun sommaire"
            }
          ]
        }'
  ```

* **Notes:**

---

**Search Keywords**
----
  Performs a search over all keywords and returns faculty members who match that keyword. Queries have a strict structure for validation; The boolean operators OR, AND must be capitalized, multiword phrases must be wrapped in double quotes.

  Examples:

  `"geological processes" OR storms` 
  
  `software AND engineer`

* **URL** `/search`

* **Method:** `GET`
  
*  **URL Params**

   **Required:**
 
   `query=[string]`

   * Boolean query to apply to the keywords objects.

   **Optional:**

   `dept=[string]`

   * Department fileter to apply to the results. Can have multiple departments seperated by commas. If given, only Faculty who have the given department will be returned.

* **Data Params** `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```json
    {
        "data": [
            {
                "faculty_id": 141,
                "name": "Gerhard.Reuter",
                "full_name": "Reuter, Gerhard",
                "email": "greuter@ualberta.ca",
                "department": "Earth And Atmospheric Sciences",
                "google_scholar": "",
                "orc_id": "",
                "sciverse_id": "",
                "research_id": null,
                "generated_keywords": [
                    {
                        "datasource": "profile",
                        "approach_id": 1,
                        "keywords": [
                            "alberta weather clouds",
                            "severe local storms",
                            "severe convective storms",
                            "storms prediction",
                            "storm modelling"
                        ]
                    }
                ]
            }
        ]
    }
    ```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Reason:** If query is missing, or if the given query fails validation.

* **Sample Call:**

  `curl -XGET localhost:8901/search?query="geological processes" AND storms`

* **Notes:**

  The search currently uses elastic search 'match' queries. So "geological processes" will possibly match geological or processes.

---

**Run TFIDF**
----
  This endpoint should contain more functionality. Currently it can only run TFIDF,but ideally, it should have a library of possible workflows that can be run.

* **URL** `/workflow`

* **Method:** `POST`
  
*  **URL Params**

   **Required:**
 
   `run=[string]`

   * The workflow to run. In current state, only supports `tfidf`.

   `faculty=[integer]`

   * The faculty id to run the workflow on.


* **Data Params** `None`

* **Success Response:**

  The workflow was successfully.
  * **Code:** 200 <br />
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST<br />
    **Reason:** Missing required parameter, or run is not a valid workflow.

* **Sample Call:**

  `curl -XPOST localhost:8901/workflow?run=tfidf&faculty=370`

* **Notes:**

---

**Create Lexicon**
----
  The Lexicon is used for key generation approach 5. It pulls common keywords directly from the text. If the lexicon is empty when keywords are generated, the resulting keyword objects are also empty.

* **URL** `/lexicon`

* **Method:** `POST`
  
*  **URL Params** `None`

* **Data Params**

  The request must be of `Content-Type: application/json`. Data should be a list of strings that represent keywords to match. 

  Example:

  ```json
  {
    "data": ["software engineering", "satellites", "geological processes"]
  }
  ```

* **Success Response:**

  The Lexicon has been created and added to the database.

  * **Code:** 200 <br />
 
* **Error Response:**

  * **Code:** 500 INTERNAL ERROR <br />
    **Reason:** The content did not pass validation.

  * **Code:** 400 BAD REQUEST <br />
    **Reason:** Content was not JSON.

* **Sample Call:**

  ```json
  curl -XPOST localhost:8901 \
  -H "Content-Type: application/json" \
  -d '{
        "data": ["software engineering", "satellites", "geological processes"]
      }'
  ```

* **Notes:**
