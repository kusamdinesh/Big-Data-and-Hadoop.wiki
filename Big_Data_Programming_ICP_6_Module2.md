### Procedure :

*  ### Import the dataset

Import the dataset as a csv file and create data frames directly on import ,then create graph out of the data frame created

### Input :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/code1.png)

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/code2.png)

Edges output is as follows

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/edges-output.png)

Vertices output is as follows

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/vertices-output.png)

* ### Triangle Count

The trianglecount function computes the number of triangles passing through each vertex.

### Input :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/triangle.png)

### Output :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/triangle-output.png)

* ### Find Shortest Paths w.r.t. Landmarks

### Input :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/shortest.png)

### Output :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/shortest-output.png)

* ### Apply Page Rank algorithm on the dataset

PageRank works by counting the number and quality of links to a page to determine a rough estimate of how important is the website.

### Input :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/page.png)

### Output :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/page%20edges.png)

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/page%20vertices.png)

* ### Save graphs generated to a file

The graphs that are generated for both the vertices and the edges are to be stored in a seperate vertices and edges folder.

### Input :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/input_5.png)

### Output :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/output_5.png)

### Bonus

### Procedure :

1. Apply Label Propagation Algorithm

### Input :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/label.png)

### Output :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/label-output.png)

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/label%20select%20output.png)

2. Apply BFS algorithm

This algorithm finds the shortest path from one vertex to another vertex.

### Input :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/bfs.png)

### Output :

![](https://github.com/kusamdinesh/Big-Data-and-Hadoop/blob/master/ICP6_Module2/Documentation/bfs-output.png)

### References :

https://spark.apache.org/docs/latest/graphx-programming-guide.html
https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html