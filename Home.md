# KDM - ICP6
### ROHITA GOPARAJU - 7

### Objective:
The objective of this ICP is to:
* Find an open source text data and run the source code on this new data with different number of topics and words and show your pyLDAvis visualization.
* Write down the differences/similaritiesyou observed while running the model on different number of topics and words.

### Introduction:
LDA is an NLP approach in which we can extract the good topics from the given set of random topics. It extracts the topics from the documents and also allocates which word comes under which topic in the particular document.
LDA achieves the above mentioned steps in three ways:
1. _You tell the algorithm how many topics you think there are_: You can either use an informed estimate (e.g. results from a previous analysis), or simply trial-and-error.

2. _The algorithm will assign every word to a temporary topic_: Topic assignments are temporary as they will be updated in Step 3. Temporary topics are assigned to each word in a semi-random manner.

3. The algorithm will check and update topic assignments, looping through each word in every document. For each word, its topic assignment is updated based on two criteria:

* How prevalent is that word across topics?
* How prevalent are topics in the document?

### Dataset used:
The dataset I've used is the very famous and one of the most interesting datasets: **Netflix titles**, which has a set of movies and tv shows it's director, cast, country, descriptions, etc. I got this dataset from kaggle which is an open source for machine learning datasets.
I worked specifically on the **description** column of this dataset.

### Code:


### Output screenshots:



