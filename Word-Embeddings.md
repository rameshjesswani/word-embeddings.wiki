### Motivation 
* In order to enable the computers to extract the information from the text, we need to convert words present in the text, in the form of numerical data
* To convert the text into numerical data, there is naive way called **one-hot representation** or **bag-of-words** approach
* **One-hot representation**
* * We can represent word **tiger** with entry 1 and all other words in column as 0
* * Like this, for every word, we can specify 1 for that word and rest of words are represented as 0
* * But there will be problems due to that:
* * * It is very cumbersome for the computers as they have to deal with these huge columns, as for each word we need one column to represent, where respective word would have entry 1 and rest other words will be represented by 0
* * * One-hot representation does not reveal any similarity or relations between words, like **tiger** is very similar to **tigers**. Because, **dot product** of two vectors will be always **0** due to **one-hot representation**.
* * * They are likely to run into over-fitting, this means our machine learning algorithms are likely to focus on random fluctuations of ones and zeros, can be considered as patterns. In other words, machine learning algorithm may learn noise 


### Introduction

* Also known as **vector space model**, **Distributional semantic model**, **Distributed representation**, and **Semantic vector space** 
* Word Embedding is an approach that represent words in the form of vectors and also captures their meaning. 
* Furthermore, words with similar meaning lie closer to each other in the vector space. 
* They were introduced to overcome the problems of simpler bag-of-word model. 
* **Bag-of-word Model** 
* * For a given text, it only extracts the unigram words(i.e. terms) and form unordered list of words.
* * It does not involve information such as POS tag, syntax, semantics, bigrams and trigrams.
* * Only the unigram words are used to represent the document or text passage. That's why it is called as **Bag-of-words**
* * Each word is represented by a one-hot vector, a sparse vector in the size of the vocabulary. Where 1 in the entry represents the current word and 0 in all other entries. 

### Applications
* Compute similarities between words
* Create groups of related words
* Use as features in text classification
* Document clustering
* NLP tasks
* * Part of speech tagging
* * Sentiment Analysis
* * Syntactic parsing