## Introduction
Youtube recommender suggesting videos to watch next, an e-commerce application suggesting new products that a customer might be interested to purchase. In this project, we primarily focus on Event recommendation systems which recommend relevant events that the users might be interested to attend. Traditionally, Event based recommender systems need different algorithms compared to an item recommender that recommends books or movies. We explore as to what techniques work best for event recommendations.

## Approach
Traditional recommender system algorithms such as collaborative filtering would not work well for event recommendations. The following reasons explain some of the reasoning behind not formalising our problem as recommendation modelling.

### 1- Sparse collaborative information: 
For user/event based collaborative filtering model to be useful, there must be considerable overlapping of transactions between events and users which is not true in our case. The transactions data provided is too sparse for collaborating filtering to make useful recommendations.
New item problem: Fundamentally, an event is very different from a book or movie consumption as there would be no consumption before the event occurs and it cannot be reused. It could be a similar kind of event but some of it’s features such as start time and attendance list would be different.

### 2- Limited training data: 
In our case specifically, there are users and events that don’t have an entry in the training data.

### 3- Available custom features:
Custom features derived from the provided features of users and events may best determine the similarity between user and event and generate meaningful recommendations.

For the above reasons, we model this problem as a binary classification problem in which given a pair of user and event, we classify whether the user is interested in attending the event. Overall, the recommendation system can be divided into three phases- feature extraction, interest prediction and generation of recommendations.
