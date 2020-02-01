1. Create a Directory in HDFS using "-mkdir":

          hdfs dfs -mkdir /files/cloudera/

2. Load files from local system to hdfs using "-copyFromLocal":

         hdfs dfs -copyFromLocal shakespeare.txt /files/cloudera/

         hdfs dfs -copyFromLocal word_list.txt /files/cloudera/

3. Append word_list dataset to Shakespeare dataset using "-appendToFile" command and save it into HDFS using "-put":

	hdfs dfs -appendToFile word_list.txt /files/cloudera/shakespeare.txt

               | hdfs dfs -put -  /files/ICP1.txt