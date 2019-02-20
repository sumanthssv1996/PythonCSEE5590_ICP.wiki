**Name:** Sumanth Sanakkayla

**Class Id:** 33

**Problems:**

***

1) **Aim:** Apply naive bayes algorithm to iris dataset and then try to find the accuracy of the classifier.

**Procedure :** 
i) first load the iris dataset using pandas

ii) Then we use cross validation to split the dataset into training data and test data. Here test data is 20% of dataset.

iii) use GuassianNB() to create a classifier. Then train the classifier using training data . And then try to predict the output for the test data using that classifier.

iv) Find the accuracy using the score method. 

**OUTPUT:**

![](https://github.com/sumanthssv1996/PythonCSEE5590_ICP/blob/master/icp4/1.png?raw=true)

2) **Aim:** Apply Support Vector machine to the same iris dataset and see the accuracy.

**procedure:** 

i) load dataset and split the dataset into training data and test data. 

ii)use LinearSVC() to create a linear SVC classifier. Train the classifier and then predict the output on test data

iii) we see that the accuracy of linearsvc is more than naive bayes because naive bayes have an assumption that there is no correlation between input features.

**OUTPUT :** 

![](https://github.com/sumanthssv1996/PythonCSEE5590_ICP/blob/master/icp4/2.png?raw=true)

3) **Aim :** Apply Support vector machine with rbf as kernel and find the accuracy.

**procedure:**

i) use svm.svc method with kernel= 'rbf' '

ii) We see that the accuracy is more than the linear svc. This classifier classifies the data non linearly.

**OUTPUT:**

![](https://github.com/sumanthssv1996/PythonCSEE5590_ICP/blob/master/icp4/3.png?raw=true)