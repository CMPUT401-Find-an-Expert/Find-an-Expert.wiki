### [Key Generator Class Diagram](https://github.com/CMPUT401-Find-an-Expert/Find-an-Expert/blob/master/images/uml/Key_Generator.png)
The Key Generator does the bulk of the work in the system. Much of our code create multiple approaches to generating keywords. We've laid out a simple class that we created implementations of approaches, each providing a new method of creating keywords listed below. 

Each approach will be registered with the Keyword Generator, which will iterate over all the registered approaches when generating keywords. It returns a structure of <approach_id, Array<keywords: String>> pairs which will let the user know which keywords generated each keyword.
<p align="center">
<img src="https://raw.githubusercontent.com/CMPUT401-Find-an-Expert/Find-an-Expert/master/images/uml/Key_Generator.png" width="90%" alt="Key Generator Class Diagram"/>
</p>

### Approaches 
1. Generic - Gets word frequency approach without stopwords.
2. RAKE - 
3. TextRank - 
