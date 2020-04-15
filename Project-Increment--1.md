# COVID-19 TWITTER ANALYSIS
## COURSE: BIG DATA PROGRAMMING


### PROJECT INCREMENT-1
















<br>Vidyullatha Lakshmi Kaza- 8 <br>
     Aparna Manda- 11 <br>
   Lohitha Yenugu- 19 <br> <br>
Extracted COVID-19 related Live Stream Tweets using Python, performed analysis on data using Map-Reduce and Hive in Increment-I.

Python Code to extract live stream twitter data:
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/9.png)
 

Collected Tweets:
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/10.png)










Map Reduce program to count the tweets by each user:
 

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/11.png)

Starting HDFS namenode and datanodes:
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/12.png)
Loading input data from local to HDFS:
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/13.png)
Running MapReduce:
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/14.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/15.png)

 





HDFS File Structure:
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/16.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/17.png)

Output File:
 

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/18.png)


Hive Queries:
Create Tweets Table:
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/1.PNG)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/2.PNG)
Load Twitter Data into Tweets table:
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/3.PNG)










Query 1: Fetch top users with more number of tweets
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/4.PNG)
 




Query 2:  Retweet count
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/5.PNG)












Query 3: Tweets per minute
 
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/6.PNG)






Query 4: Tweets on Layoffs
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/7.PNG)
Query 5: Tweets on USA
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Project/8.PNG)

Work Completed:
•	Collected Data
•	Analyzed data using map reduce and hive


Responsibility:
Vidyullatha Lakshmi Kaza- Analyzed twitter data using hive queries.
Aparna Manda- Collected live streaming twitter data 
Lohitha Yenugu- Map Reduce job to analyze twitter data

Work to be Completed:
•	Analyzing data using Spark SQL


