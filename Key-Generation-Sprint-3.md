For sprint 3 we have done:

### Approaches 
1. Optimization of [RAKE](https://codelingo.wordpress.com/2017/05/26/keyword-extraction-using-rake/) - It's a domain independent keyword extraction algorithm which tries to determine key phrases in a body of text by analyzing the frequency of word appearance and its co-occurance with other words in the text. (better performance and configuration)
3. [TextRank](https://github.com/davidadamojr/TextRank) - It provides a score for each sentence in a text, then you can take the top-n sentences and sort them as they appear in the text to build an automatic summary (now integrated into BFEX and working)
4. [TFIDF](https://en.wikipedia.org/wiki/Tf%E2%80%93idf) - Built into Elastic (started work)

### Tests
We test if each algorithm works and produces some scores for each keyword from documents. We have run coverage tests and every file has almost 100% coverage.