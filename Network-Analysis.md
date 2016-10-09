# Link Analysis
Link Analysis is the analysis of the connections and relationships that a user has formed with other users on social media, in this case - Twitter. The analysis is performed against static users on Twitter, if the requesting user has created a connection or formed a relationship with one or more of the static users.

## Static Users
These are users that are predefined, setup specifically for this project, that act as people who are in authoritative positions - i.e. heads of departments, researchers who manage a research group, team leaders, etc.

# Topic Detection
This is an important part of the project, and a key stage in the applications pipeline. It is the determination of what subject/topic a user - on Twitter - is posting/talking about, thus determining the context of the Tweet. It has two stages, firstly, the pre-processing of the Tweets and finally, making a request to the Monkey Learn classifier to discover the topics.

## Pre-processing
Tweets come with a lot of meta-data. Before the Twitter feed of a user can be sent to the Monkey Learn classifier, to determine the topics they are posting about, each of the Tweets in the feed need to be 'cleaned'. This cleaning process, otherwise called pre-processing, in this case, removes URLs, usernames, the hash-tags (#), and repeating characters (replacing them with just once instance of the character). The hash-tags are not completely removed from the Tweet string, in this instance just the hash-tag character # is removed as the text, from the hash-tag, can be useful when performing topic detection.

Finally, once the above has been performed, the Tweet string is checked to see to ensure that the remaining string is not just white-space - if it is, then it is discarded from the feed data set as it contains no useful information.

## Monkey Learn
Monkey Learn offer a generic topic classifier, that has already been developed and trained, to classify English text against a broad and generic topic tree. Through their own analysis, the classifier has an accuracy of 87% - which is high.

Once the Tweet feed has been pre-processed, it is packaged up into a JSON object and sent as part of the POST data to the Monkey Learn server (which hosts the generic topic classifier, which is identified as a classifier ID in the POST URL). After the request has been processed by the server, it responds by sending back a JSON array which contains the results. The returned array is ordered such that each entry corresponds to a text (in the Tweet feed), i.e. the first string in the list is the first entry in the array. Each of these results contain a label (the topic name) and the probability that the text is a member of that topic. In some instances, a text can be a member of multiple topics so the one with the highest probability is used.

# Module
Everything that is discussed on this page has been packaged up into an independent module, available [here](https://github.com/JonoCX/NetworkAnalysis).