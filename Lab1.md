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
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Facebook/1.png)
**Reducer:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Facebook/2.png)
**Input/Output:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Facebook/3.png)

**2. Use Case:** Implement MapReduce algorithm to perform analysis on Youtube dataset. Using dataset perform some Analysis and draw out some insights like what are the top 10 rated videos on YouTube, who uploaded the most number of videos. <br>
**Problem Statement 1:** Find out what are the top 5 categories with maximum number of videos uploaded. <br>
**Mapper:**
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/1.png)
**Reducer:** <br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/2.png) 
**Input/Output:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/3.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/4.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/5.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/6.png)
 
**Problem Statement 2:** Find the top 10 rated videos on youtube. <br>
**Mapper:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/7.png)
**Reducer:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/8.png)
**Input/Output:** <br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/9.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/10.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/11.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Youtube/12.png)
3. Consider one of the following use cases,
A. Zomato Restaurants Data https://www.kaggle.com/shrutimehta/zomato-restaurants-data

**HIVE USECASE** <br>
a. Create a Hive Table including Complex Data Types <br>
b. Use built-in functions in your queries <br>
c. Perform 10 intuitive questions in Dataset <br>



**Create Table:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/1.png)
**Load Data:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/2.png) 



**Queries:** <br>
1.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/3.png)
2.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/4.png)
3.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/5.png)
4.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/6.png)
5.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/7.png)
6.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/8.png)
7.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/9.png)
8.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/10.png)
9.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/11.png)
10.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Hive/12.png)
**SOLR USECASE** <br>
a. Create a Solr Collection including our own Field Types <br>
b. Perform 10 intuitive questions in Dataset <br>
c. Record the time execution for the queries. <br>

**Create Solr Collection:**
 

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/12.png)

**Load Dataset:**
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/13.png)
**Queries:** <br>
1.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/2.PNG)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/1.PNG)
2.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/3.PNG)
3.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/4.PNG)
4.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/5.PNG)
5.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/6.PNG)
6.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/7.PNG)
7.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/8.PNG)
8.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/9.PNG)
9.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/10.PNG)
10.<br>
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab1/Solr/11.PNG)