## Name : Barath Naravula Loganathan

### UMKC Student ID : 16628941

### Class Student ID : 28

***
**Question**

# **Spark programming**

_**Write a spark program for the following Machine Learning Tasks**_

A group of primatologists wants to study the details of the daily movement, activities, and interactions of 
a group of 6 chimpanzees living on "chimp island" - a natural,though somewhat open habitat about 50 
meters in diameter, bounded on all sides by water, in the San-Diego zoo. Since they don't want to sit all 
day every day recording the second-by second positions and activities of the chimps, they have come to 
you, a computer vision expert, for automated assistance. They are interested in both compiling statistics 
about the movement and location of individuals, and in the frequency and locations of different 
interactions and activities (feeding, sleeping, grooming, fighting, etc.) They are willing to help in labeling 
relevant activities, even to the point of answering a few hundred quick questions per day of data (what's 
she doing here?), but they don't want to sit through 24 hours of video to do it. Ultimately they want an 
automated database that they can use to find out how many hours a day chimp Jane sleeps and where, 
histogram preferred eating locations, obtain statistics on who grooms whom, etc.  

1.Implement to build a linear regression model for selected two parameters for chimpanzee’s daily movement, activities and interaction. Define your own datasets. 

2.Implement K-Means clustering for the clusters of the chimpanzee’s activities. Define your own data sets. 

**Solution:**

_**1.Linear Regression**_ 

Assumption and scenario of dataset:

Chimp island is divided in 5 x 5 grid and labeled all 25 grid of location coordinate such as 1.1,1.2,1.3...5.5,
then in each location grid, we gather probability of 6 chimpanzees drinking water.(You can see grid lablel and six probability ) 

Parameter 1 : GPS location index

Parameter 2 : Probability of chimpanzee drinking in that area (0 to 1 - probability value)

Predication : From linear regression model we can predict the drinking habit of all six chimpanzees and build water ponds and fountains from the predication of data model

_Input:(Location grid and Probability of drinking habit)_

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_3/Documentation/input1.png)

_Output:_

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_3/Documentation/output1.png)

_**2. K-Means clustering**_

Clustering all six individual chimpanzee's GPS cordinate for feeding habit all over the chimp island based on previous kind of grid location.

_Input:(Location grid of feeding habit)_

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_3/Documentation/input2.png)

_Output:_

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_3/Documentation/output2.png)

# _**Video Annotation:**_

Build a simple application to give the summary of a video by 
using Clarifai API. Using OpenImg 
Library to the key-frame images from the clarifai API. 

_Summarized the whole video into three summary_

1.Giving the summary all UNIQUE label only out of total label

2.Presenting all top confidence score in order of highest to lowest , also summarizing where that confidence score is found in which image 

3.Presenting the above mentioned summary in image from larger to smaller fontsize based on confidence score

_Summary(1 & 2) as Text : _

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_3/Documentation/output3.png)

_Summary(3) in Image:_

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_3/Documentation/output4.png)

