# Spark Streaming

### Aim :
* Spark Streaming using Log File Generator.
* Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
* Spark Streaming for Character Frequency using TCP Socket.

### Task 1 : Spark Streaming using Log File Generator.

Here, lorem.txt is considered as input and file.py is used for generating and creating log files from this text file.

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/file.PNG?raw=true)

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/streaming.PNG?raw=true)

### Output :

Initially execute the streaming.py file and then execute the file.py which generates the log files and saves them in the log folder.

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/file%20output.PNG?raw=true)

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/log%20files.PNG?raw=true)

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/streaming%20output%201.PNG?raw=true)

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/streaming%20output%202.PNG?raw=true)

### Task 2: Spark Streaming for TCP Socket.

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/characterfreq.PNG?raw=true)

### Output :

Initially, start the port 6000 using the netcat command in cmd and then execute the wordcount.py program.

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/2-output1.PNG?raw=true)

Then, any lines typed in the terminal running the netcat server will be counted and printed as output every second.

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/2-output2.PNG?raw=true)



### Bonus: Spark Streaming for Character Frequency using TCP Socket.

This is similar to the previous part of this ICP, the only difference is that in the first part we count the words, but here we count the individual characters.

### Input :

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/characterfreq.PNG?raw=true)

### Output:

Initially, start the port 6000 using the netcat command in cmd and then execute the characterfreq.py program.

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/3-output1.PNG?raw=true)

Then, any lines typed in the terminal running the netcat server will be counted and printed as output every second.

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/raw/master/ICP4/Documentation/3-output2.PNG?raw=true)

### References :

https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html