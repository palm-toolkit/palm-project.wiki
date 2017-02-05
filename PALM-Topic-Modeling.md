## Topic Modeling 

In machine learning and natural language processing, a topic model is a type of statistical model for discovering the abstract "topics" that occur in a collection of documents. Topic modeling is a frequently used text-mining tool for discovery of hidden semantic structures in a text body. PALM makes use of MALLET (Machine Learning for Language Toolkit) in order to extract topics over our set of documents covering publications from researchers, conferences and circles. 

In case you have already cloned the PALM-Toolkit repository please make sure to pull the latest changes from palm-analytics, palm-core and palm-web. These are responsible for Topic Modeing algorithms we have implemented. Together with this update, please find the correct version of database [[here|https://www.dropbox.com/sh/juzdkhdgvki5dpm/AAB-PxnRWNbfjhJadHXDBzNCa?dl=0]].

### How to Instal Mallet in my computer?
On the official page of MALLET (http://mallet.cs.umass.edu/) it is found a really simple tutorial of how to install MALLET on your pc. 

### How to integrate MALLET on already built PALM project?
* First download the MALLET repository on MALLET page. We make use of MALLET 2.08 version. You can find also MALLET on our repository. 
* To include MALLET together with palm-analytics you have to run the following under Mallet>Run As> Maven Build:  
![](https://cloud.githubusercontent.com/assets/9299450/22627535/14b0ccac-ebc5-11e6-8879-c7b69f22934d.png)


### How to build the whole PALM project
* First we reach the run configurations as in the picture below:
![](https://cloud.githubusercontent.com/assets/9299450/22627536/15c0e28a-ebc5-11e6-8ad1-4bff844f50a6.png)

* Define the Configurations properly as specified 
![](https://cloud.githubusercontent.com/assets/9299450/22627538/17b731c0-ebc5-11e6-849f-75b7d8b391e0.png)

### Further Information
In case you are a local user please make sure to run for the first time the following classes. They help fetch the data from the database and web pages. It is important as the current version of Topic Modelling is based on files stored locally on your machine in the format requested by MALLET. 

![](https://cloud.githubusercontent.com/assets/9299450/22628404/d8c9719e-ebd3-11e6-84c0-7e0716ff57ad.png)

### Now you are ready to start using the Topic Modeling on PALM-Toolkit. For any question please refer to one of the developing team working on this project. :)