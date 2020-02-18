# **ICP3**
***
### **Problem Statements:**
**Matrix Multiplication Program using MapReduce**<br>

**Features:**
Two input files are passed separately and retrieved using command " hadoop jar /home/cloudera/bdp/MatrixMultiplication/MatrixMultiplication.jar/ MatrixMultiplication /ICP3/ip/* /ICP3/op/"

**Mapper Code**
![](https://github.com/mandaaparna/Big-Data-Programming/blob/master/ICP/ICP3/7.PNG?raw=true)

**Reducer Code**
![](https://github.com/mandaaparna/Big-Data-Programming/blob/master/ICP/ICP3/8.PNG?raw=true)

**Input**<br>
![](https://github.com/mandaaparna/Big-Data-Programming/blob/master/ICP/ICP3/9.PNG?raw=true)

**Output**<br>
![](https://github.com/mandaaparna/Big-Data-Programming/blob/master/ICP/ICP3/10.PNG?raw=true)

**Configurations:**
1. create the project and adding the hadoop libraries to the project using the following steps:
    * Right-click on WordCount project and select "Properties". Click on "Java Build Path"
    * click on Add External Jars, then, File System > usr > lib > hadoop. Select all jars.
2. export the project as a jar file using the following steps:
    * RightClick on projectName>Export>java>jar file>browse>finish