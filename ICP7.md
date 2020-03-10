**In class Programming 7:**

**Problem:**

Write a document and include your CQL screen shots for the commands below.
Use the datasets provided to you in class and create a KEYSPACE with the name “test” or use appropriate KEYSPACE according to your choice. You have the flexibility to change data according to your requirements.

1.List the empID,ename,jobtitle,and hiredate of employee from the employee table.

2.List the name,salary of the employees who are clerks.

3.List the name,job,salary of every employee joined on 'february 18, 2000'

4.List name and annual salary of all the employees.

5.Display employees' names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.


**Output:**

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/ICP7/1.png)

**query-1:**  This query displays the employee_id,lastname,jobtitle,and hiredate of employees from employee table

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/ICP7/2.png)

**query-2:** This Query fetches the lastname,salary of the employees who are clerks.

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/ICP7/3.png)

**query-3:** This Query fetches the lastname,job,salary of every employee joined on ‘february 18,2000'

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/ICP7/4.png)

**query-4:** This query fetches the lastname and salary of all the employees.

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/ICP7/5.png)

**query-5:** This query fetches the employees' lastnames, salary and managerid of those employees whose salary is 45000 from employee table

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/ICP7/6.png)

**BONUS** Write a query that displays last names with first letter capitalized and all other letters in lowercase and length of lastnames whose lastnames start with J, G or S.

![](https://github.com/Lohithayenugu/BigDataProgramming/blob/master/ICP7/7.png)

**Configurations:**

1. Check whether java and python(version 2.7 is preferred) are installed on the system and check for the versions using command:

* Java -version 

* python --version

2. Download the latest Cassandra version from Apache Cassandra website and set the path accordingly.

3. Run cassandra.bat -f in command prompt(Administrator mode).

4. open another cmd, navigate to cassandra bin folder and run "cqlsh". Create a keyspace "test" and execute the queries in CQL.

**References:**

1. https://wiki.apache.org/cassandra/

2. https://tutorialspoint.com/

