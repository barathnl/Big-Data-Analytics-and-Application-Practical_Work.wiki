## Name : Barath Naravula Loganathan

### UMKC Student ID : 16628941

### Class Student ID : 28

***
**Question**

# **Spark programming**

_**Write a spark program for the following Machine Learning Tasks.**_

Create your own dataset for Image Classification Problem.Use the workflow as discussed in the Tutorial 
4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained.In  the  Wiki  Page,  include  a  brief  description  of  your  dataset  and  purpose  behind  image  classification problem 

## _**Solution**_

**Data Set** - BDAA Project - Global Warming

**Data Category** - 5 category in Global Warming as Below


***

**Step 1** - Creating the key descriptor from my train data set of global warming 

`val data = images.map {
      case (name, contents) => {
        val desc = ImageUtils.descriptors(name.split("file:/")(1))
        val list = ImageUtils.matToString(desc)
        println("-- " + list.size)
        list
      }
}.reduce((x, y) => x ::: y)
`

**Screen-shot of created Key descriptor of my dataset - Global Warming:**

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_4/Documentation/1.png)


***

**Step 2** - Computing K mean 

`// Cluster the data into {#400} classes using KMeans
    val numClusters = 400
    val numIterations = 20
    val clusters = KMeans.train(parsedData, numClusters, numIterations)
    // Evaluate clustering by computing Within Set Sum of Squared Errors
    val WSSSE = clusters.computeCost(parsedData)
println("Within Set Sum of Squared Errors = " + WSSSE)`  

**Screen-shot of created Kmean of my dataset - Global Warming:**

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_4/Documentation/2.png)


***

**Step 3** - Computing Histogram by SIFT

`    val data = images.map {
      case (name, contents) => {
        val vocabulary = ImageUtils.vectorsToMat(kMeansCenters.value)
        val desc = ImageUtils.bowDescriptors(name.split("file:/")(1), vocabulary)
        val list = ImageUtils.matToString(desc)
        println("-- " + list.size)
        val segments = name.split("/")
        val cat = segments(segments.length - 2)
        List(categories.value.indexOf(cat) + "," + list(0))
      }
}.reduce((x, y) => x ::: y)`

**Screen-shot of created Histogram of my dataset - Global Warming:**

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_4/Documentation/3.png)

***

**Step 4** - Computing DecisionTreeModel

`val model = DecisionTree.trainClassifier(training, numClasses, categoricalFeaturesInfo, impurity, maxDepth, maxBins)`

`val DecisionTreeModel = DecisionTree.trainClassifier(parsedData, numClasses, categoricalFeaturesInfo, bestimpurity, bestmaxdepth, maxBins)`

**Screen-shot of created DecisionTreeModel Matrix of my dataset - Global Warming:**

Screen-shot - Decision Tree Matrix

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_4/Documentation/4.png)

Screen-shot - Decision Tree Generated successfully

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_4/Documentation/5.png)


***

**Step 5** - Predication test data set

**Screen-shot of predication of test dataset:**

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_4/Documentation/6.png)


***

**Step 6** - Computing Accuracy 


**Screen-shot of Accuracy Level of test dataset:**

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_4/Documentation/7.png)

