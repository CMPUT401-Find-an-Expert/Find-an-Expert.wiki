for sprint 2 we have started:

### Approaches 
1. Generic - Gets most frequent words without stopwords. (working, but badly)
2. [RAKE](https://codelingo.wordpress.com/2017/05/26/keyword-extraction-using-rake/) - It's a domain independent keyword extraction algorithm which tries to determine key phrases in a body of text by analyzing the frequency of word appearance and its co-occurance with other words in the text. (working)
3. [TextRank](https://github.com/davidadamojr/TextRank) - It provides a score for each sentence in a text, then you can take the top-n sentences and sort them as they appear in the text to build an automatic summary (works but outside of sprint 2 code)
4. [TFIDF](https://en.wikipedia.org/wiki/Tf%E2%80%93idf) - Built into Elastic (have not started much work)

### Tests
We test if each algorithm works and produces some scores for each keyword from documents. We have run coverage tests and every file has 100% coverage.