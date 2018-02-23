### [Key Generator Class Diagram](https://github.com/CMPUT401-Find-an-Expert/Find-an-Expert/blob/master/images/uml/Key_Generator.png)
The KeyGenerator does the bulk of the work in the system. Much of our code create multiple approaches to generating keywords. We've laid out a simple class that we created implementations of approaches, each providing a new method of creating keywords listed below. 

Each approach will be registered with the KeywordGenerator, which will iterate over all the registered approaches when generating keywords. It returns a structure of <approach_id, Array<keywords: String>> pairs which will let the user know which keywords generated each keyword.
<p align="center">
<img src="https://raw.githubusercontent.com/CMPUT401-Find-an-Expert/Find-an-Expert/master/images/uml/Key_Generator.png" width="90%" alt="Key Generator Class Diagram"/>
</p>

### Approaches 
1. Generic - Gets most frequent words without stopwords.
2. [RAKE](https://codelingo.wordpress.com/2017/05/26/keyword-extraction-using-rake/) - It's a domain independent keyword extraction algorithm which tries to determine key phrases in a body of text by analyzing the frequency of word appearance and its co-occurance with other words in the text.
3. [TextRank](https://github.com/davidadamojr/TextRank) - It provides a score for each sentence in a text, then you can take the top-n sentences and sort them as they appear in the text to build an automatic summary
4. [TFIDF](https://en.wikipedia.org/wiki/Tf%E2%80%93idf) - Built into Elastic

### Tests
We test if each algorithm works and produces some scores for each keyword from documents.
Get professors from elastic
Getting scrapp from elastic
Is the data present in elastic

