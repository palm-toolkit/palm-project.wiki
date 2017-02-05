![](https://cloud.githubusercontent.com/assets/9299450/22627535/14b0ccac-ebc5-11e6-8879-c7b69f22934d.png)## Topic Modeling 

In machine learning and natural language processing, a topic model is a type of statistical model for discovering the abstract "topics" that occur in a collection of documents. Topic modeling is a frequently used text-mining tool for discovery of hidden semantic structures in a text body. PALM makes use of MALLET (Machine Learning for Language Toolkit) in order to extract topics over our set of documents covering publications from researchers, conferences and circles. 

### How to Instal Mallet in my computer?
On the official page of MALLET (http://mallet.cs.umass.edu/) it is found a really simple tutorial of how to install MALLET on your pc. 

### How to integrate MALLET in the already built PALM project?
* First download the MALLET repository on MALLET page. We make use of MALLET 2.08 version. You can find also MALLET on our repository. 
* To include MALLET together with palm-analytics you have to run the following under Running Configurations:  **clean install -Dmaven.test.skip=true**

### How to build the whole PALM project
Go on Run Configuration: **clean tomcat7:run** 



