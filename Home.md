# KDM - ICP6
### ROHITA GOPARAJU - 7

### Objective:
The objective of this ICP is to:
* Find an open source text data and run the source code on this new data with different number of topics and words and show your pyLDAvis visualization.
* Write down the differences/similarities you observed while running the model on different number of topics and words.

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

![Screen Shot 2020-03-08 at 9 02 44 PM](https://user-images.githubusercontent.com/22124420/76177082-07566780-6181-11ea-919e-09bb962c0e6c.png)

![Screen Shot 2020-03-08 at 9 02 53 PM](https://user-images.githubusercontent.com/22124420/76177084-09b8c180-6181-11ea-8232-f05a6fbd85b9.png)

### LDA_Analysis:
case - 1:
No of topics identified: 7
No of words used: 4
![Screen Shot 2020-03-08 at 9 10 10 PM](https://user-images.githubusercontent.com/22124420/76177140-44baf500-6181-11ea-8dc6-6373b8c30044.png)

case - 2:
No of topics identified: 10
No of words used: 8

![Screen Shot 2020-03-08 at 9 24 53 PM](https://user-images.githubusercontent.com/22124420/76177933-9ebcba00-6183-11ea-9f83-8bcd7e8157ff.png)

case - 3:
No of topics identified: 5
No of words used: 4
![Screen Shot 2020-03-08 at 9 26 57 PM](https://user-images.githubusercontent.com/22124420/76177936-9fede700-6183-11ea-898d-659bc05fa819.png)

### Compare/Contrast between 3 cases:

* As the topics increase, they tend to overlap with each other more
* As the topics decrease, they seem to give a sufficient amount of gap between them
* So, when we have more topics the overlapping and the relationship between them can be easily found 
* Whereas, if we have fewer topics, they seem to be more diverse in what that specific topics are about




