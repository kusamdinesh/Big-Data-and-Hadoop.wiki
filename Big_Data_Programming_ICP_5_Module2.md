## Procedure :

1. Import the dataset

Import the dataset as a csv file and create data frames directly on import, then create graph out of the data frame created

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/import.PNG?raw=true)

2. Concatenate chunks into list & convert to DataFrame

I performed concatenation of two columns named 'lat','lan' from the Stations dataframe.

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/concat.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/concat%20output.PNG?raw=true)

3.Remove duplicates

The 'distinct' command is used to check for any duplicate values in the dataframes.

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/distinct.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/distinct%20output.PNG?raw=true)

4. Name Columns, Output DataFrame, Create vertices

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/1.PNG?raw=true)

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/2.PNG?raw=true)

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/few%20output.PNG?raw=true)

5.Show some vertices

### Input:

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/vertices,edges.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/vertices%20output.PNG?raw=true)

6. Show some edges

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/vertices,edges.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/edges%20output.PNG?raw=true)

7. Vertex in-Degree

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/indegree.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/indegree%20output.PNG?raw=true)

8. Vertex out-Degree

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/outdegree.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/outdegree%20output.PNG?raw=true)

9. Apply the motif findings

The motif findings is nothing but finding the sub-graphs which can be traversed in either ways. Here, the pattern which is considered is 'a to b' and 'b to a'.

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/motifs.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/motifs%20output.PNG?raw=true)

## Bonus:

Vertex degree

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/vertexdegree.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/vertexdegree%20output.PNG?raw=true)

2. What are the most common destinations in the dataset from location to location

This is being done using the groupby function and set the limit to 10 inorder to display the top 10 common destinations.

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/common.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/common%20output.PNG?raw=true)

3. What is the station with the highest ratio of in degrees but fewest out degrees. 

As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.
This is being implemented using the join operation.

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/high%20few.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/high%20few%20output.PNG?raw=true)

4. Save graphs generated to a file

The graphs that are generated for both the vertices and the edges are to be stored in a seperate vertices and edges folder.

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/save.PNG?raw=true)

### Output :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP5/Documentation/save-output2.PNG?raw=true)

### References :

https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html#motif-finding