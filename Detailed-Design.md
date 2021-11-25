### Requirements:
* Reads a file or data store to fetch the configuration to obtain URLs for RSS, Identified/Known web pages and generic root web page to be crawled.
* Verify the URL index cache if these URLs have been read recently then do not process.
* Verify that the domains of the these URLs are not present in robots.txt (to eliminate unwanted URLs)
* Download the web pages into an object store such as S3
* Should be able to scale to read multiple webpages

### Design
* Decomposing the url dispatcher from the parser gives us the advantage of making them to scale independently and have multiple url dispatcher as a producer and parser as a consumer. 
* Allowing the system to download the webpages without having them to process immediately respects the social politeness 