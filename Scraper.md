for sprint 2 we have done:

### Data Sources
1. Faculty profile pages - currently gets all the useful text from the html content, the researchID link and the orcID link
2. OrcId - currently just posts the url in elastic search, does not scrap this yet
3. Research Id - currently just posts the url in elastic search, does not scrap this yet

### Tests
Every file except one in the component/scraper directory is 100% tested with pytest. We have a code coverage report that shows how much progress we have made. For the project overall the code coverage is 84% meaning 84% of all lines of code have a test to prove they are working.