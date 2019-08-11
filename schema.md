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

# QnA Based Data
Unlike wiki-based portals, knowledge building in QnA-based portals like, Stack overflow\footnote{https://stackoverflow.com/} and Quora\footnote{https://www.quora.com/}, develops through a series of discussions on a particular topic. The highlight of these portals is the explicitness of knowledge as the crowd provides question specific answers.

Portals like *Stack Overflow* and *Ask Ubuntu* are part of *Stack Exchange Network*. Currently, there are 185 QnA-based portals maintained by Stack Exchange. Domain of these portals varies from programming to music. Similar to Wikipedia, Stack Exchange provides data dump of its websites in XML format. Data dump of each portal contains eight XML files, namely *Posts.xml*, *PostHistory.xml*, *Users.xml*, *Comments.xml*, *Tags.xml*, *Votes.xml*, *Badges.xml* and *PostLinks.xml*, each of which contains different set of information. For example, *Posts.xml* contains all the questions and answers. *Users.xml* contains information related to all the users, *Comments.xml* contains comments of posts and related information. 


![StackOverflow](https://user-images.githubusercontent.com/49437655/62830037-0ed28400-bc25-11e9-9e37-572bfa49b34a.jpg)


Most of the QnA portals follow a similar kind of structure as depicted in above figure. A user can perform various tasks like asking a question, answering, posting comments, upvoting or downvoting a post, etc. Domain-specific portals like Stack Overflow and Math Overflow are known to provide good solutions to specific questions. Whereas, general QnA portals like Quora and Yahoo! Answers are famous for covering a wide range of topics. Quora and Yahoo! Answers do not release their dataset, but researchers have crawled research specific datasets from these portals.

Based on the design of QnA portal, every question sequentially accumulates posts like answers, comments, votes, etc. Our aim is to combine the data of these portals into sequential knowledge building format. A *thread* is defined as a question and all the posts related to it (answers, comments, votes, scores, etc.) \cite{wang2015analytical}. We represent the information of each thread in the form of knowledge data. A question, an answer or a comment associated with a timestamp is considered as an instance of Knol-ML. For example, a question $q_1$ may arrive at time $t_1$, followed by an answer $a_1$ at time $t_2$ ($t_1 < t_{2}$). The answer $a_1$ may get multiple comments. Hence, a post (question, answer or comment) arriving at timestamp $t_i$ will be considered as $i^{th}$ instance ($\forall t_i < t_{i+1}$). There could be multiple information associated with each instance like *upvotes*, *downvotes*, *editors' detail*, etc. All such information will be represented within the corresponding instance. 

![QnA_to_knml](https://user-images.githubusercontent.com/49437655/62830049-683ab300-bc25-11e9-93e2-ee53f32f3565.jpg)

Above figure represents a Stack Overflow thread. A single Knol-ML file can have multiple threads, each described within **<KnowledgeData>** tag. The tags **<Tag>** and **<Credit>** store the category of the topic discussed in a thread and reputation for a post respectively. Extra information like editors' biography, badge details, etc., can be represented using the extension mechanism. All the QnA-based knowledge building portals maintain the basic structure of threaded questions and answers making it feasible to represent in Knol-ML format.