IN CLASS EXERCISE#4

QUESTION:1.	Create a Spark project, to perform the data statistics about 10 abstracts.
Data Statistic Tasks:
* Word Count Statistics
* Parts of Speech Statistics
* WordNet Statistics
* Medical Word Statistics

1. Word count
In this section, shown during class, need update one paragraph to a group of abstracts.
![](https://github.com/flarefansy/CS5560/blob/master/ICP4/ICP4.png)

2. Parts of Speech
We ran a spark program to call "CornNLP.java" by using "CornNLP.returnSentences" for spilt sentence from single abstract and "CornNLP.returnPOS" for single words' part of speech from sentence. 
![](https://github.com/flarefansy/CS5560/blob/master/ICP4/POS.png)
The output of total number on nouns and verbs:
![](https://github.com/flarefansy/CS5560/blob/master/ICP4/POS2.png)

3. WordNet
Simply update one paragraph to a group of abstracts since spark version is provided.
![](https://github.com/flarefansy/CS5560/blob/master/ICP4/wordNet_icp4.png)

4. Medical Word
Ran a calling java program to call "RESTClentGet", "RESTClientGet.getMedWords(id)" is applied for calling the bioNLP to check medical vocabulary.
![](https://github.com/flarefansy/CS5560/blob/master/ICP4/NLP1.png)
Extract the diversity and ids of each word from abstracts.
![](https://github.com/flarefansy/CS5560/blob/master/ICP4/NLP2.png)