### Features developed in Increment-2:
1. Sentiment Analysis of tweets using Map Reduce <br>
2. Data Analysis of tweets using Cassandra 

### Introduction:
Data analysis on tweets pertaining to COVID19. The entire world is shutdown due to the virus and we wanted to know the public opinion on this situation. So, we collected their opinion through tweets. Collected real-time tweets talking about the corona virus with keywords- COVID19, Corona and performed analysis using big data technologies- Map Reduce, Hive, Cassandra and Map Reduce sentimental analysis.

### Background:
Analyzed twitter data- json structure to extract useful attributes <br>
https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/intro-to-tweet-json <br>
Twitter data preprocessing to remove characters like spaces, new lines and commas that might cause issues during csv encoding.

### Dataset:
Collected real-time tweets using twitter streaming api- tweepy. Extracted features - tweet_date, tweet_user, tweet_text, is_retweet, is_quote, quoted_text. <br>
tweet_date – timestamp<br>
tweet_user – text<br>
tweet_text – text<br>
is_retweet – boolean<br>
is_quote – boolean<br>
quoted_text – text<br>

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/1.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/2.png)
### Analysis of data/Implementation/Results:
<h4><b>Use Case 1:</b> Twitter data sentimental analysis using Map Reduce</h4>
Analyzed the sensitivity of tweets. Divided tweets into 3 categories- positive, negative, and neutral and displayed count for each category. 

<h4>Data: Loaded input file to hdfs and displayed</h4>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/3.png)
<h4>Code:</h4>
Created class- SpecialSymbolRemover for data preprocessing to remove urls in the tweets as they do not contribute to sensitivity of tweets. <br>

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/4.png)
Created class- StopWordsRemover for data preprocessing to remove stop words from data. Stop words like- a, to, pronouns are removed as they do not define tweet sensitivity.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/5.png) 
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/6.png)

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/7.png) 


<h4>Main class- SentimentAnalysis</h4>
Created map, reduce jobs and added afinn-111 file to cache.<br>
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/8.png)
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/9.png)

<h4>Mapper class- TwitterMapper</h4>
In the mapper class, loaded file from the cache and created map out of it. In the map function, for each tweet sentiment is calculated by summing each word sentiment. The output of map function is (sentiment_category, 1). Example: (positive, 1)<br>
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/10.png)

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/11.png) 

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/12.png) 

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/13.png)


<h4>Reducer class- TwitterReducer</h4>
In the reducer class, each tweet category is summed for the final output.<br>
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/14.png)
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/15.png)


<h4>Output:</h4>  

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/16.png)

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/17.png)
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/18.png)

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/19.png)

<h4><b>Use Case 2:</b> Twitter data sentimental analysis using Cassandra</h4>
Useful analysis on tweets are performed using complex queries and user defined functions(UDFs).<br>
<h4>Create Table:</h4>
Twitter_data table is created with 6 columns- date, user, is_retweet, is_quote, text, quoted_text. Primary key is  a composite key with columns (date,user).
 

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/20.png)

<h4>Load Twitter data:</h4>
COVID19 csv file is loaded into twitter_data table with more than 2 lakh records.
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/21.png)
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/22.png)

<h4>Analysis 1: Display the users and their tweet count</h4>
Cassandra does not support GROUPBY clause. To perform group by on the user column to count the tweets by each user, created UDFs- cumulateCounter and groupCountByUser. CumulateCounter maps each user to 1 if it is a new user else increments the existing count.
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/23.png)

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/24.png) 

<h4>Analysis 2: Count the number of retweets</h4>
To perform GROUPBY aggregation on is_retweet column, created UDFs- cumulateCounter2 and groupCountByRetweet. CumulateCounter2 aggregates retweets by their Boolean value- false and true.   

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/25.png) 

<h4>Analysis 3: Display users and their tweets whose username starts with character ‘L’</h4>
Cassandra directly does not support LIKE operator. To display user tweets whose username starts with ‘L’, SASI index is created on user column.
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/26.png)

<h4>Analysis 4:  Display tweets that are tweeted after date- '2020-04-13' </h4>
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/27.png)

<h4>Query 5: Display table data in json format</h4>
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/28.png)

### Work Completed (95%):
•	Collected Data <br>
•	Analyzed data using map reduce and hive <br>
•	Analyzed data using Cassandra <br>
•	Performed sentiment analysis using map reduce <br>




<h4>Responsibility:</h4>
Vidyullatha Lakshmi Kaza- 34% <br>
Aparna Manda- 33%  <br>
Lohitha Yenugu- 33% <br>

<h4>Work to be Completed:</h4>
Analyzing country-wise tweets using Spark SQL



<h4>References:</h4>
1. [https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/intro-to-tweet-json](https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/intro-to-tweet-json) <br>
2. [https://cassandra.apache.org/doc/latest/cql/dml.html](https://cassandra.apache.org/doc/latest/cql/dml.html) <br>
3. https://stackoverflow.com/questions/17342176/max-distinct-and-group-by-in-cassandra <br>
4. https://docs.datastax.com/en/cql-oss/3.3/cql/cql_reference/cqlCreateAggregate.html <br>

