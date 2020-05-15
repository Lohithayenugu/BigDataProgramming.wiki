<h1 align="center">COVID-19 TWITTER ANALYSIS </h1>
<h1 align="center">COURSE: BIG DATA PROGRAMMING</h1>
<h1 align="center">TEAM 4</h1>
<br>
<br>
<h2 align="center">FINAL REPORT</h2>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<div align="right">
<p>Vidyullatha Lakshmi Kaza- 8 </p>
<p>Aparna Manda- 11</p>
<p>Lohitha Yenugu- 19</p>
</div>

### Introduction:
Data analysis of tweets pertaining to COVID19. The entire world is shut down due to the virus and we wanted to know the public opinion on this situation. So, we collected their opinion through tweets. Collected real-time tweets talking about the coronavirus with keywords- COVID19, Corona, and performed analysis using big data technologies- Map Reduce, Hive, Cassandra, and Map Reduce sentimental analysis.

### Background:
Analyzed twitter data- JSON structure to extract useful attributes <br>
https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/intro-to-tweet-json <br>
Twitter data preprocessing to remove characters like spaces, newlines, and commas that might cause issues during CSV encoding.

### Features developed:
1. Twitter data collection on COVID-19 <br>
2. Map Reduce to count tweets by each user <br>
3. Data Analysis of tweets using Hive <br>
4. Sentiment Analysis of tweets using Map Reduce <br>
5. Data Analysis of tweets using Cassandra <br> 
6. Twitter Data Analysis using Spark SQL <br>

### Data Collection:
### Python Code to extract live-stream twitter data as CSV:
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/9.png)

### Python Code to extract live-stream twitter data as JSON:
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/19.png) 

### Collected Tweets:
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/10.png)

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
<h3><b>Use Case 1:</b>Map Reduce program to count the tweets by each user</h3>

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/11.png)

### Starting HDFS namenode and datanodes:
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/12.png)
### Loading input data from local to HDFS:
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/13.png)
### Running MapReduce:
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/14.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/15.png)

 

### HDFS File Structure:
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/16.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/17.png)

### Output File: 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/18.png)

<h3><b>Use Case 2:</b>Data analysis of tweets using Hive</h3>
### Create Tweets Table:
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/1.PNG)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/2.PNG)

### Load Twitter Data into Tweets table:
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/3.PNG)

Query 1: Fetch top users with more number of tweets
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/4.PNG)

### Query 2:  Retweet count
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/5.PNG)

### Query 3: Tweets per minute
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/6.PNG)

### Query 4: Tweets on Layoffs
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/7.PNG)

### Query 5: Tweets on USA
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/8.PNG)

<h3><b>Use Case 3:</b>Twitter data sentimental analysis using Map Reduce</h3>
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

<h4><b>Use Case 4:</b> Twitter data sentimental analysis using Cassandra</h4>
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


<h4><b>Use Case 5:</b> Twitter data sentimental analysis using Spark SQL</h4>
<h4>Load json data into SparkContext</h4>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/20.png)

<h4>Analysis 1: Display the count of the tweets that are retweeted</h4>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/21.png)

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/22.png)

<h4>Analysis 2: Display the top 5 users with highest number of tweets along with count</h4>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/23.png)

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/24.png)

<h4>Analysis 3: Display the top 5 users with highest number of quoted tweets along with count</h4>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/25.png)

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/26.png)

<h4>Analysis 4: Display the number of tweets taking about 'United States'</h4>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/27.png)

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/SS/28.png)

### Work Completed (100%):
• Collected Data <br>
• Analyzed data using map-reduce and hive <br>
• Analyzed data using Cassandra <br>
• Performed sentiment analysis using map-reduce <br>
• Analyzed data using Spark SQL <br>


<h3>Responsibility:</h3>
 Vidyullatha Lakshmi Kaza- 34% <br>
 Aparna Manda- 33%  <br>
 Lohitha Yenugu- 33% <br>


<h3>References:</h3>
1. https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/intro-to-tweet-json<br>
2. https://cassandra.apache.org/doc/latest/cql/dml.html <br>
3. https://stackoverflow.com/questions/17342176/max-distinct-and-group-by-in-cassandra <br>
4. https://docs.datastax.com/en/cql-oss/3.3/cql/cql_reference/cqlCreateAggregate.html <br>

