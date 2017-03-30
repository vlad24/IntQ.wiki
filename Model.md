There are the following entities that are interesting from the point of persistence:

### QUESTION

Questions are inserted via an admin panel or a special submission form priovided for a user.

* questionId -- primary key
* categoryId -- foreign key to category
* language -- English | Russian
* diffuculty -- easy | medium | hard
* questionContent -- question itself (e.g. What does the 'volatile' keyword means?)
* questionAttachmentId -- foreign key to attachment(optional). Attachment is some piece of code or an image.
* answer -- answer to a question. (e.g. The variable can be modified in different threads with guaranteed atomic r/w in happens before relation) 
* plusAmount -- amount of users who liked this question.
* minusAmount -- amount of users who disliked this question. Enables to calculate rating. (e.g. plusAmount/(plusAmount+minusAmount))

### CATEGORY
This entity is hierarchical.
* id
* name
* parent ???

### ATTACHMENT
* id
* url
* size ???

### SUGGESTION
A question submitted by a user, but that has not been checked by a moderator. Should be isolated from checked questions.