# Profile:
- The faculty of science page
- We scrape the description
- Example: https://www.ualberta.ca/science/about-us/contact-us/faculty-directory/william-allison

# ResearchId:
- A page of a professor's papers, with an optional description and set of keywords
- We scrape the titles, description and keywords
- Example: http://www.researcherid.com/ProfileView.action?returnCode=ROUTER.Success&Init=Yes&SrcApp=CR&queryString=KG0UuZjN5WlSDh3Egt%252BvR7KcT2noXjIhnW%252FR6Bpj4HU%253D&SID=8DB5vtYkojbZ3HWK92t

# ResearchId Abstracts:
- Abstracts of papers found on the ResearchId page
- We scrape these abstracts
- Example: http://apps.webofknowledge.com/InboundService.do?customersID=RID&mode=FullRecord&IsProductCode=Yes&product=WOS&Init=Yes&Func=Frame&DestFail=http%3A%2F%2Fwww.webofknowledge.com&action=retrieve&SrcApp=RID&SrcAuth=RID&SID=8DB5vtYkojbZ3HWK92t&UT=WOS%3A000383838400002

# Google Scholar:
- A page of the titles of a professor's papers
- We scrape the titles
- Example: https://scholar.google.ca/citations?user=KffJRdgAAAAJ&hl=en&oi=sra

# nserc:
- NSERC Grants were originally taken from the Government of Canada database in CSV format. We then used a script to filter the CSV to only University of Alberta professors, and change the format from CSV to JSON. That JSON can then be submitted in via the /grants endpoint. The script can be found under web/bin/process_nserc.py.

# OrcID
- unable to complete.
- Example: http://orcid.org/0000-0002-8461-4864