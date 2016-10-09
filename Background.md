# Twitter
Twitter is a popular micro-blogging social media service that enables users to post messages, Tweets, of up to 140 characters in length. The topic of each Tweet depends on what the user wished to post about, this project will determine the topic of each Tweet through topic detection. User's form a variation of different relationships with each other, an individual is able to subscribe to other user's Tweets, this is known as ___following___ a user. Being friend of a user is the following relationship that only goes one-way, i.e. if user ___A___ follows user ___B___ then ___A___ is a friend of ___B___. However, if two users follow each other, then this is known as a friendship.

While users are able to form relationships with each other, they are also able to interact with each other:
* ___Retweeting___: Forwarding Tweets to their own timeline, an act in which the users followers are able to see the retweeted Tweet. This spreads information through the Twitter universe.
* ___Liking___: Formally favourite, is an action commonly used to show appreciation or agreement for a Tweet.
* ___Mentioning___: The ability to respond to, or comment on, another user's Tweet.
* ___Direct Messages___: Private messages sent between two or more users. These are not accessible via the public Twitter API.

# Network Analysis
Network Analysis, more specifically social network analysis, is the process of investigating the social structures on social media services through the use of network and graph theories. The networks are structured in terms of ___nodes___ (users, objects, or resources) and ___edges___ (relationships, interactions, or links) between them. As an example, in the context of Twitter; the nodes are the people (users) that use the service and the edges are the following/friend relationships and the various interaction types discussed previously.

# Topic Detection
Topic Detection is the process of inferring the topic of raw text through comparing it to other pre-detected texts.

# Tools & Technologies Used
* ___[Monkey Learn](http://monkeylearn.com/)___: A scalable cloud computing platform for text analysis and where machine learning algorithms can be trained and ran instantly. Is used during the topic detection stage.
* ___[Twitter4J](http://twitter4j.org/en/index.html)___: A third party Twitter API that provides methods (Java) for accessing the Twitter API. Used to farm the Tweets of a user.
* ___[Android](https://www.android.com/intl/en_uk/)___: A mobile operating system developed and maintained by Google. The 'AuthenticateMe' application is developed to run on the Android platform.
* ___[Fabric](https://get.fabric.io/)___: A tool developed by Twitter as a plug-in for Android Studio. It provides a short-hand method of properly authenticating users - providing a log-in splash screen.
* ___[Java](https://java.com/en/download/)___: An object-orientated language that is used throughout the project.
* ___[SQLite](https://www.sqlite.org/)___: An embedded relational database management system. It's used to store the authentication attempts by users.
