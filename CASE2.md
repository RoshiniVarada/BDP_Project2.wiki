# **Team Members and collaboration:**

**Roshini varada         -- Hadoop MapReduce Algorithm**

**Sarika Reddy Kota      -- Spark DataFrames**

**Pallavi Arikatla       -- Spark streaming task**

**Zakari, Abdulmuhaymin  -- Spark Graphx task**

# **Idea:**

i) To Create Dataframe on given csv file and run spark queries for pattern recognition, topic discussion on DataFrames.

ii)To Perform any 5 queries in Spark RDD’s and Spark Data Frames.

# **Usage of Project:**

i) A Spark DataFrame is a distributed collection of data organized into named columns that provides operations to filter, group, or compute aggregates, and can be used with Spark SQL. 

ii)DataFrames can be constructed from structured data files, existing RDDs, tables in Hive, or external databases.

# **Software Required:**

Python3

Pyspark

Jupyter Notebook

Github

# **Implementation:**

* For the initial setup, Install pyspark, findspark and then initialize the findspark.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/1.PNG)

## **a) Create a Spark DataFrame using one of datasetsandtry to use all different StructType.**

* First Create a data frame using the world cup matches data set and then rename the columns.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/creating_dataframe.PNG)

* Rename the columns and then printing the schema.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/3.PNG)

* Now Change the required columns into integer data type

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/4.PNG)

## **b) Perform 10 intuitive questions in Dataset**

### **QUERY 1:**

To find the top 5 home teams with highest number of goals.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_1.PNG)

### **QUERY 2:**

To find the top 10 matches with highest number of goals.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_2.PNG)

### **QUERY 3:**

To find the number of matches held year wise.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_3.PNG)

### **QUERY 4:**

To find the number of matches in each group stage.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_4.PNG)

### **QUERY 5:**

To find the teams with the count of winning matches.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_5.PNG)

### **QUERY 6:**

To find the matches that held with extra time given.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_6.PNG)

### **QUERY 7:**

To find the top 5 stadiums occupied with the highest number of spectators for the matches.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_7.PNG)

### **QUERY 8:**

To find the matches those held on 8th June 1958.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_8.PNG)

### **QUERY 9:**

To find the maximum all type of goals which are scored year wise.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_9.PNG)

### **QUERY 10:**

To describe type of goals which gives count,mean,min and max.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_10.PNG)

### **QUERY 11:**

To find the number of matches played in the year 1954.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Query_11.PNG)

## **c) Perform any 5 queries in Spark RDD’s and Spark Data Frames.**

* Create RDD with the data set worldcup matches and ran queries on data frame.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/Create_Rdd.PNG)

### **QUERY 1:**

To find the total number of goals scored by a winning team in all the matches.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/rdd_Query_1.PNG)

### **QUERY 2:**

To find the number of times each country has won the cup.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/rdd_Query_2.PNG)

### **QUERY 3:**

To find the countries with highest number of matches played in all the years.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/rdd_Query_3.PNG)

### **QUERY 4:**

To find the records with winner and the country as same.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/rdd_Query_4.1.PNG)

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/rdd_Query_4.2.PNG)

### **QUERY 5:**

To find the distinct countries in the records.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/rdd_Query_5.PNG)

### **QUERY 6:**

To fetch records where country is USA.

![](https://github.com/RoshiniVarada/BDP_Project2/blob/master/CASE-2/Outputs/rdd_Query_6.PNG)

## **Challenges Faced:**

It was bit challenging to write the queries which differentiate itself with other queries being used. I also tried to perform above queries which are different from one another.

## **Milestones and Integration of the Project:**

We could successfully complete this project, which has four use cases. As there are 4 Use cases we have chosen based our choice and worked accordingly so, it was not difficult as we have worked independently.  

## **Links of other Cases:**

Use-case1: Hadoop Map reduce Algorithm

Project-link- https://github.com/RoshiniVarada/BDP_Project2/tree/master/CASE-1

Wiki-link- https://github.com/RoshiniVarada/BDP_Project2/wiki/CASE1

Use-case3: Spark streaming 

Project-link- https://github.com/RoshiniVarada/BDP_Project2/tree/master/CASE-3

Wiki-link-- https://github.com/RoshiniVarada/BDP_Project2/wiki/CASE3

Use-case4: Spark Graphx

Project-link- https://github.com/RoshiniVarada/BDP_Project2/tree/master/CASE-4

Wiki-link-- https://github.com/RoshiniVarada/BDP_Project2/wiki/CASE4

### **VIDEO LINK:**

https://www.youtube.com/watch?v=Ii-m_Zb3QCs


