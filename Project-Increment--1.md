COVID-19 TWITTER ANALYSIS
COURSE: BIG DATA PROGRAMMING


PROJECT INCREMENT-1
















Vidyullatha Lakshmi Kaza- 8
     Aparna Manda- 11
   Lohitha Yenugu- 19
Extracted COVID-19 related Live Stream Tweets using Python, performed analysis on data using Map-Reduce and Hive in Increment-I.

Python Code to extract live stream twitter data:

 

Collected Tweets:
 











Map Reduce program to count the tweets by each user:
 



Starting HDFS namenode and datanodes:
 
Loading input data from local to HDFS:
 
Running MapReduce:
 

 





HDFS File Structure:
 
 

Output File:
 




Hive Queries:
Create Tweets Table:
 

Load Twitter Data into Tweets table:
¬¬ 










Query 1: Fetch top users with more number of tweets
 
 




Query 2:  Retweet count
 













Query 3: Tweets per minute
 







Query 4: Tweets on Layoffs
 
Query 5: Tweets on USA
  

Work Completed:
•	Collected Data
•	Analyzed data using map reduce and hive


Responsibility:
Vidyullatha Lakshmi Kaza- Analyzed twitter data using hive queries.
Aparna Manda- Collected live streaming twitter data 
Lohitha Yenugu- Map Reduce job to analyze twitter data

Work to be Completed:
•	Analyzing data using Spark SQL


