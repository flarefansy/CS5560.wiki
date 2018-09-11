CS5560 Knowledge Discovery Management
Lab Assignment #1

Question:
1.	Check Project Details in the google sheets for Potential Data Sources.
2.	Mine 10 unique publications abstracts relevant to your “Project Topic” from the Data Sources (Use Abstract Download Code)
3.	Report Data Statistics (e.g. Year of Publication, Number of terms presented in the paper, Number of images & graphs)
4.	Perform Basic NLP (Tokenization, Lemmatization) and provide the statistics
5.	Perform Valid Word Filtering & Valid Medical Word Filtering and provide the statistics

Answer:
1. According to the requires of sheets, I statistics as two forms, first one includes word count, words verified by WordNet and Words verified by BioNLP. The report has already submitted on Blackboard.

2. I collected 10 papers from NCBI and adopted the code shared last week "Retrive_abstract" tool to extract abstracts from each paper. Meanwhile, post on Github at "abs" folder.

3. Statistic step:
* Apply RESTClientGet.java (shared in "code" folder) to verify medical words on bioNLP.
![](https://github.com/flarefansy/CS5560/blob/master/Lab%20assignment%20-1/screenshots/LAB1_bioNLP.png)
Input data will be the PMID of each paper and this code is able to help us extract the tile, abstract and medical words verified & classified by BioNLP, the classification includes five different subjects, shown in the report. We don't need to edit code but only configuration, "BioConcept input_file format".

* Apply WordNetSpark.scala to statistic the number of abstracts' word and word verified by WordNet dataset.
![](https://github.com/flarefansy/CS5560/blob/master/Lab%20assignment%20-1/screenshots/LAB1_WORDCOUNT.png)
I edited the code to output the amount of data we need. At line 22nd, WordSet.size() is able to output the length of element in WordSet, which is the abstract split by each word. For another data, I set up an accumulator, and every time if the word is verified by WorkNet, then accumulator add "1". In that case, I'm able to find out the amount.

* Extract POS and NER from abstracts by using Main.java.
![](https://github.com/flarefansy/CS5560/blob/master/Lab%20assignment%20-1/screenshots/LAB1_TOKEN.png)
In this case, the code has already been able to extract POS and NER word by word. So, I set up a if code for POS on verb and noun and NER respectively. Every time if the word is positive for noun or verb or NER, then the relative list will be added this word. At last, I just need statistic each list, then can find out the information of each sets.

* Apply SparkOpenIE.scala to extract triplets for each sentence in abstracts.
![](https://github.com/flarefansy/CS5560/blob/master/Lab%20assignment%20-1/screenshots/LAB1_TRIPLETS.png)
During ICE3, we have been already to extract triplets from txt file. So, in this project, I just need feed in the matching file of my abstracts, then able to extract the triplets of that paragraph.