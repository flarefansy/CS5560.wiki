In Class Assignment #5

1.	Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.
* Find out the top TF-IDF words for the above input.
* Find out the top TF-IDF words for the lemmatized input.
* Find out the top TF-IDF words for the n-gram based input.

2.	Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words
 
* Try without NLP
* Try with Lemmatization
* Try with NGrams


Answer:
1. TF-IDF section, we do three tasks individually.
a. The top TF-IDF words for the above input. 
![](https://github.com/flarefansy/CS5560/blob/master/ICP5/Part1_words.png)

b. The top TF-IDF words for the lemmatized input.
![](https://github.com/flarefansy/CS5560/blob/master/ICP5/part1_lem.png)

c. The top TF-IDF words for the n-gram based input.
![](https://github.com/flarefansy/CS5560/blob/master/ICP5/part1_ngram.png)

2. Find word2vec of words by utilizing the TF-IDF we obtained.
a. Try without NLP
![](https://github.com/flarefansy/CS5560/blob/master/ICP5/part2_word.png)

b. Try with Lemmatization
![](https://github.com/flarefansy/CS5560/blob/master/ICP5/part2_lem.png)

c. Try with NGrams
![](https://github.com/flarefansy/CS5560/blob/master/ICP5/part3_ngram.png)