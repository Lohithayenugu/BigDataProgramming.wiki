# CSEE5590/CS490: Big Data Programming 
## LAB ASSIGNMENT #1
### Team 4:
Aparna Manda(11) <br>
Lohitha Yenugu(19)

**1. Use Case: Hadoop MapReduce Algorithm** <br>
Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop. <br>
Finding  Facebook  common  friends: <br>
Facebook  has  a  list  of  friends  (note  that  friends  are  a  bi-directional thing on Facebook. If I'm your friend, you're mine). They also have lots of disk space and  they  serve  hundreds  of  millions  of  requests every  day.  They've  decided  to  pre-compute calculations  when  they  can  to  reduce  the  processing  time  of  requests.  One  common  processing request  is  the  "You  and  Joe  have  230  friends  in  common"  feature.  When  you  visit  someone's profile, you see a list of friends that you have in common. We're going to use MapReduce so that we can calculate everyone's common friends once a day and store those results. Later on it's just a quick lookup. We've got lots of disk, it's cheap. <br>
Example (What is the Key/Value Pair?) Assume  the  friends  are  stored  as  Person -> [List of Friends], our friends list is then:<br>
A -> B C D <br>
B -> A C D E <br>
C -> A B D E <br>
D -> A B C E <br>
E -> B C D <br>
The result after reduction is: <br> 
(A B) -> (C D) <br>
(A C) -> (B D) <br>
(A D) -> (B C) <br>
(B C) -> (A D E) <br>
(B D) -> (A C E) <br>
(B E) -> (C D) <br>
(C D) -> (A B E) <br>
(C E) -> (B D) <br>
(D E) -> (B C) <br>
When D visits B's profile, we can quickly look up (B D) and see that they have three friends in common, (A C E). <br>
**Mapper:**
 
**Reducer:**
 
**Input/Output:**
 

**2. Use Case:** Implement MapReduce algorithm to perform analysis on Youtube dataset. Using dataset perform some Analysis and draw out some insights like what are the top 10 rated videos on YouTube, who uploaded the most number of videos. <br>
**Problem Statement 1:** Find out what are the top 5 categories with maximum number of videos uploaded. <br>
**Mapper:**
 



**Reducer:**
 
**Input/Output:**
 
 

 
 
**Problem Statement 2:** Find the top 10 rated videos on youtube.
**Mapper:**
 
**Reducer:**
 
**Input/Output:**
 
 
 
 

**3. **Consider one of the following use cases,
A. Zomato Restaurants Data https://www.kaggle.com/shrutimehta/zomato-restaurants-data

**HIVE USECASE** <br>
a. Create a Hive Table including Complex Data Types <br>
b. Use built-in functions in your queries <br>
c. Perform 10 intuitive questions in Dataset <br>



**Create Table:**
 
**Load Data:**
 



**Queries:** <br>
1.
 

2.
 








3.
 










4.
 









5.
 









6.
 
7.
 
8.
 
9.
 








10.
 


**SOLR USECASE** <br>
a. Create a Solr Collection including our own Field Types <br>
b. Perform 10 intuitive questions in Dataset <br>
c. Record the time execution for the queries. <br>

**Create Solr Collection:**
 



**Load Dataset:**
 
**Queries:** <br>
1.
 
 
2.
 
3.
 

4.
 
5.
 
6.
 
7.
 
8.
 
9.
 


10.
 
