# CSEE5590/CS490: Big Data Programming 
## LAB ASSIGNMENT #2
### Team 4:
Aparna Manda(11) <br>
Lohitha Yenugu(19)

**1. Use Case: Spark MapReduce Algorithm** <br>
Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark. <br>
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
**Input:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Facebook/1.png)
**Code:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Facebook/2.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Facebook/3.png)
**Output:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Facebook/4.png)

**2. Use Case:** Spark Data Frames <br>
a. Create a Spark DataFrame using one of the datasets and try to use all different StructType. <br>

b.Perform 10 intuitive questions in   Dataset (e.g.: pattern recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of the box. <br> 

c.Perform any  5  queries in  Spark  RDD’s and  Spark  Data  Frames.  Compare the results. <br>

d.Every query used should differentiate itself with other queries being used. A query cannot be the same except change in the column and data.
 
**10 Queries** <br>
1. The country that was the winner for the highest number of times. <br>
2. The year in which there were maximum craze and attendance for the games. <br>
3. Home Team Goals and Away Team Goals for each stage <br>
4. Referees with the highest number of matches <br>
5. Home Team Goals for Winners <br>
6. Countries that hosted the highest world cup matches <br>
7. No of matches in the year 1934 and in Estadio Centenario stadium <br>
8. Captains of Teams of Final Matches for all Years <br>
9. Number of matches of referee Macias Jose <br>
10. Display all Goal-Keeper Names <br>

**5 Queries Comparing RDD's and DF's** <br>
1. Winner of 1930 <br>
2. Years Uruguay was the winner <br>
3. Display Year, Country when Attendance was greater than 500.00 <br>
4. Display Year Country Winner where Hosted Country was the Winner <br>
5. Display Year, Winner, Runners-Up, Third, Fourth where the USA was in Winner, Runner-Up, Third, Fourth <br>

**Input:** <br>
_WorldCups.csv as WC View_
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/1.png)
_WorldCupMatches.csv as Matches View_
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/2.png)
_WorldCupPlayers.csv as Players View_
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/3.png)
**Code:**
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/4.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/5.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/6.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/7.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/8.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/9.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/10.png)
**Output:*
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/11.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/12.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/13.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/14.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/15.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/16.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/17.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/18.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/19.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/20.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/21.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/22.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/23.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/24.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/25.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/26.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/27.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/28.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/29.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/30.png)
![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Spark/31.png)

3. Spark Streaming Task <br>
a. Perform Word-Count on Twitter Streaming Data using Spark.

**Code**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Twitter/1.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Twitter/2.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Twitter/3.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Twitter/4.png)
**Output:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Twitter/5.png) 
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Twitter/6.png) 

4. Spark Graphx Task <br>
a. Perform Page Rank <br>

**Input** <br>
_Meta-groups.csv as vertices View _ <br>
_Vertices of graph are 100 records of Meta-groups.csv_ <br>
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Graph/1.png)

_Group-edges.csv as edges View_ <br>
_Edges of graph are 500 records of Group-edges.csv_ <br>
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Graph/2.png)

**Code:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Graph/3.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Graph/4.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Graph/5.png)
**Output:**
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Graph/6.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Graph/7.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Graph/8.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Graph/9.png)
 ![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/Lab2/Graph/10.png)

b. State importance of using graphx on the chosen dataset. <br>
The importance of a group can be measured the weights of the groups it is connected to and thus GraphX would be the best-fit for the dataset and Page Rank algorithm would be the perfect algorithm to determine the importance of the groups.