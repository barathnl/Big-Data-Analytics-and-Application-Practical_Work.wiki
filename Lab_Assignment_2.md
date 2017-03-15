## Name : Barath Naravula Loganathan

### UMKC Student ID : 16628941

### Class Student ID : 28

***
**Question**

_Spark Programming:_
 
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.

**_Solution_** 

Taking two different text file containing two different set of NEWS, then we split it by use of flatmap to initial word count pair as (word,1).After map, we are joining two different RDD into single RDD and then reducing word count pair by key.Later output the result to Console and save as text file

_Workflow Diagram: _ 

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_2/Documentation/Workflow.jpg)

_Transformation - 1 (Flat map):_

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_2/Documentation/Transformation1.png)

_Transformation - 2 (Union):_

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_2/Documentation/Transformation2.png)

_Action - 1 (Reduced and output to Textfile):_

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_2/Documentation/Action1.png)

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_2/Documentation/TextfileOutput.png)

_Action - 2 (Reduced and output to Console):_

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_2/Documentation/Action2.png)

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_2/Documentation/ConsoleOutput.png)