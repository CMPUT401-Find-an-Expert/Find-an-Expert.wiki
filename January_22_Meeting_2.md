# David
* the old ui uses backbone JS
* we will get a token for the API, it wont be open, we will need permissions

# Ali:
* first we explained find and expert to Ali
* his algorithm: how many bug fixes is what his algorithm does, keeping track of bugs, find main focus of bug report and then assign it to person. 
* has his would work for text, but we have to build a scrapper. He uses stack overflow tags for keys words. 
* he needs: set of key words, set of developers, set of bugs, set of assignments, set of communities (dept), set of github projects
* developers === researchers
* bug reports === publications
* his has a huge time requirement
* he has implementation for us
* his will give us 20% accuracy but if we change it then we could get 60%
* **needs to be private repo and private paper**

# Maryam
* set of reviewers, set of papers. She wants to find reviewers for papers. ground truth topic needed
* create a profile for each reviewer ( all the papers they have)
* she has a repo of the reviewers papers and they can belong to many areas called latent research area
* papers belong to areas and then you compare query paper to research papers.
* she says hers are not going to work
* Maryam will talk to eleni about how hers wont work
* you need to work with full papers for hers 
* she is trying to find a team of reviewers, we do not need team
* maybe we can change hers now?
* we could use psuedo feedback model


# Renee
* spell checker
* grouping of terms
* going over document she sent us
* she says specifically 10 words, why?
* don't throw any algorithm out
* separate each data source and search through them
* editing is not important (YAY!)
* faculty expert profiles: eleni wanted profiles renee didn't, maybe eleni wanted a middle step.
* someone would manually type in a name to add them, we do not have to track things
* she wants us to display laymen and science terms or perhaps to a suggested search (we would need two tables)
* **ordID and researchID are required for us to use**

# Need:
* meeting with eleni to talk about discrepancies between renee and her
* get info from david (he has info extracted from webpages) we need the database from him and NSERC lay 
  paragraphs
* Ali algorithm is private, need to talk to eleni
* figure out a way to generate key words (not just from stack overflow)
* figure out a way to extract date of paper/info (for Ali algorithm)
* need to think about: **query -> expansion -> similarities -> get papers**
* look up TF-IDF and psuedo feedback model. Apparently we need to use those ones (maybe)
* look up solar(TF-IDF for free), lemur(works with c++?), lucene (works with some languages)


# Start:
* we need the database, then the NSERC paragraphs and then add in the orcID and reasearcherID

# Eleni:
* faculty profiles: she meant just the keywords that we scrape
* maryam works, apparently she did this before but didn't even tell us, when we tried maryam's it worked better than solar, 
* we need all the data and then integrate it with the forum 
* spencer plant will work with us
* initially make it for the forum but screw it if it doesn't
* david will give data dump
* use the news stories, david data dump and renee sources, assume they exsist, import, then build user inferface
* get business card to explain why (renee didnt mention it but eleni did, who cares what eleni says)
* when you look up two profs, we should show what is similar, what is different
* solar does more things than elastic search for more niche things
* extension: instead of key words use natural language processing
* maybe have a fasite (the filtering thing where you click things like in kijiji)
* we need to list why you found this person and then similarities and differences and then figure out how much software they know
* leave private Ali stuff to deal with later
* find a spell checker don't make one
* we could use solar or elastic search??
* similarities and differences of researchers is for grads
* renee word always comes first, eleni knows nothing
* we can have comparision as an extension? (eleni said that comes afterward)
* ideally we would get a data dump but now we have to scrape
* if the data dump doesnt work out, then we can look at the science faculty lists
* I told her the news stories were our last priorities
* news stories are "cute and sexy" - golden quote - just show them, for names, maybe not key words
* dont choose java just cause ali is using java
* they have libraries in highlighting with is ruby, she will email me
* **get jango? do solar? do NLTK(beautiful)? if we use jango and NLTK we maybe not need solar?**