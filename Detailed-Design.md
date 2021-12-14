### Requirements:
* Reads a file or data store to fetch the configuration to obtain URLs for RSS, Identified/Known web pages and generic root web page to be crawled.
* Verify the URL index cache if these URLs have been read recently then do not process.
* Verify that the domains of the these URLs are not present in robots.txt (to eliminate unwanted URLs)
* Download the web pages into an object store such as S3
* Based on a configuration property on a URL, new urls should be generated. 
For example, 
```
    https://www.ijoy.org.in/rss.asp?issn=0973-6131;year=2021;volume=14;issue=2;month=May-August 
    In the above URL, the volume and issue can be changed to get previous issues like,
       * https://www.ijoy.org.in/rss.asp?issn=0973-6131;year=2021;volume=14**;issue=**1**;month=May-August
       * https://www.ijoy.org.in/rss.asp?issn=0973-6131;year=2021;volume=**13**;issue=**2**;month=May-August
       * https://www.ijoy.org.in/rss.asp?issn=0973-6131;year=2021;volume=**13**;issue=**1**;month=May-August
```
* Should be able to scale to read multiple webpages

### Design
* Decomposing the url dispatcher from the parser gives us the advantage of making them to scale independently and have multiple url dispatcher as a producer and parser as a consumer. 
* Allowing the system to download the webpages without having them to process immediately respects the social politeness 
![high level design steps](https://github.com/sahikranyoga/feed-url-dispatcher/blob/master/url-dispatcher-highlevel-design.png)

### Few Source Urls
* https://shodhganga.inflibnet.ac.in/simple-search?query=yoga&filter_field_1=subject&filter_type_1=equals&filter_value_1=Yoga&sort_by=score&order=desc&rpp=300&etal=0&start=0
* https://shodhganga.inflibnet.ac.in/simple-search?query=yoga&sort_by=score&order=desc&rpp=300&filter_field_1=subject&filter_type_1=equals&filter_value_1=Yoga&etal=0&filtername=subject&filterquery=Pranayama&filtertype=equals
* https://shodhganga.inflibnet.ac.in/simple-search?location=%2F&query=yoga&rpp=300&sort_by=score&order=desc&filter_field_1=subject&filter_type_1=equals&filter_value_1=Yoga&submit_filter_remove_1=X&filter_field_2=subject&filter_type_2=equals&filter_value_2=Ayurveda
* International journal of yoga: https://www.ijoy.org.in/rss.asp?issn=0973-6131;year=2021;volume=14;issue=2;month=May-August 