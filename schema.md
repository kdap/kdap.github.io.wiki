# Wiki Based Data

 Under the umbrella of Wikimedia Foundation, [Wikipedia](https://www.wikipedia.org/) is a free encyclopedia, where anyone can edit and contribute knowledge. As of August 2019, English Wikipedia contains 5,896,968 articles. Wikimedia foundation releases data dumps of Wikipedia and all of its projects on a regular basis. The data dump comprises of the following:

* Text of the current and all the previous revisions as XML files with defined [wrapper format](https://www.mediawiki.org/xml/export-0.8.xsd). 
* Information about other Wikipedia pages like *Talk*, *User Talk*, *Templates*, etc. 


<img src="https://user-images.githubusercontent.com/49437655/62819818-1daf2d00-bb78-11e9-919c-cf076811734b.jpg" width="580">


Our focus is on Wikipedia articles, which are the main source of knowledge for the people. The XML dump of articles contains information like, title and edits in the form of revisions. Each revision has details like, date and time of the edit, editors' information, comments, if any and the actual edits in text form. For every such detail a tag has been defined. The XML dump may contain multiple pages, each representing a different article. Each article is considered as **<KnowledgeData>** in Knol-ML format. Above figure depicts the Knol-ML format for Wikipedia data. The details of the tags are as follows:


* **<Title>** stores the title of the article.
* **\<Instance\>** stores all the information related to a particular edit, containing the following tags:
* **\<TimeStamp\>** stores the date and time of the edit.
* **\<Contributors\>** stores the editors' information using the subtags **\<OwnerUserId\>** and **\<OwnerUserName\>**.
* **\<EditDetails\>** stores the comment related to the edit.
* **\<Body\>** stores the actual edit in the **\<Text\>** subtag.

