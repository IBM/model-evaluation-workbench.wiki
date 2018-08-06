Welcome to the model-evaluation-workbench wiki!
# Short Name

Cognitive Model Evaluation Workbench

# Short Description

This code pattern compares Watson cognitive service models and shows various performance metrics of these models to help users to choose the model that fits their requirement.


# Offering Type

Artificial Intelligence

# Introduction

Machine learning models are numerous and are being created for achieving a specific task. This code pattern shows you a way to compare Watson Cognitive services models so as to decide which model performs better for a particular set of data. It provides user a platform to configure models, provide input data, execute and prepare performance evaluation statistics.


# Author

By [Naveen Sharma](naveen.sharma@in.ibm.com), [Mohammad Arshad](	mohd.arshad@in.ibm.com), [Muralidhar Chavan](https://www.linkedin.com/in/muralidhar-chavan-3335b638/), [Srikanth Manne](srikanth.manne@in.ibm.com)

# Code

* https://github.com/IBM/model-evaluation-workbench

# Demo

* N/A

# Video

* Will be uploaded soon

# Overview

This code pattern details about Watson cognitive service models performance evaluation and comparison.
Watson Model Evaluation Workbench application helps user with a platform to configure, execute and test cognitive models, prepare performance evaluation metrics and calculate performance statistics such as confusion matrix and ROC curve.
Different models perform differently for a given set of data. This code pattern help retrieve performance parameters of models and evaluates models so it helps users to decide which model to consider for their requirements.

This code pattern uses Java Liberty runtime, Watson Natural Language Classifier & IBM Cloud Object Storage.


# Flow

![WKSCreateProject](https://github.com/IBM/model-evaluation-workbench/blob/master/Images/Reference_Architecture.png)


1. User launches the application.
2. Cloud authenticates the request and redirects it to the application.
3. Parses input data provided for evaluating the models.
4. Invokes adapter which calls cognitive services like Natural Language Classifier, Natural Language Understanding, etc.
5. Parses the cognitive model services configuration.
6. Connects to cognitive services.
7. Gets response from cognitive services.
8. Compares the expected result with actual result and does performance evaluation.
9. Performance results are sent back to client devices
10. Performance analysis is shown on UI


# Included components

* [Java Liberty Runtime](https://console.bluemix.net/docs/runtimes/liberty/index.html#liberty_runtime) - Develop, deploy, and scale Java web apps with ease. IBM WebSphere Liberty Profile is a highly composable, ultra-fast, ultra-light profile of IBM WebSphere Application Server designed for the cloud.
* [Natural Language Classifier](https://console.bluemix.net/catalog/services/natural-language-classifier) - The Natural Language Classifier service applies cognitive computing techniques to return the best matching classes for a sentence or phrase.
* [Natural Language Understanding](https://console.bluemix.net/catalog/services/natural-language-understanding) - Analyze text to extract meta-data from content such as concepts, entities, keywords, categories, sentiment, emotion, relations, semantic roles, using natural language understanding.
* [Watson Assistant](https://console.bluemix.net/catalog/services/watson-assistant-formerly-conversation)



# Featured technologies
* [Liberty for Java](https://console.bluemix.net/docs/runtimes/liberty/index.html#liberty_runtime): Develop, deploy, and scale Java web apps with ease. IBM WebSphere Liberty Profile is a highly composable, ultra-fast, ultra-light profile of IBM WebSphere Application Server designed for the cloud.
* [Aritificial Intilligence](https://www.computerworld.com/article/2906336/emerging-technology/what-is-artificial-intelligence.html): Intelligence demonstrated by machines, in contrast to the natural intelligence displayed by humans.

# Blog

In machine learning world numerous models are being created for achieving a specific task. With so many models available as an open source to consume, how can one decide which model to use? Which model is performing better? What are the various performance parameters for different models?   
Now, the question is which model is going to be the right fit for your requirement.

This code pattern shows you a way to compare Watson Cognitive services models so as to decide which model performs better for a particular set of data. It provides user a platform to configure models, provide input data, execute and prepare performance evaluation statistics such as [confusion matrix](https://en.wikipedia.org/wiki/Confusion_matrix) and [ROC curve](https://en.wikipedia.org/wiki/Receiver_operating_characteristic).
Workbench provides Recommendations, ROC curve and summary statistics for all the configured model on single dashboard screen to enable user for selecting the best performing model.


The [code pattern](https://github.com/IBM/model-evaluation-workbench) demonstrates a way to compare Watson cognitive service models.

High level steps involved in comparing the models is
- Create models or use available models that are to be compared. 
- Develop an application which can consume these models.
- Upload the Test data with the ground truth for their supported Watson cognitive service.
- Application will compare these models that are consumed based on the real data.
- Application comes up with recommendations, ROC curve and summary statistics for all the configured models on single dashboard screen to enable user for selecting the best performing model.
- These statistics can be used for fine tuning model's parameters and selecting the best-performing model.
 
Note: 

`Multiple Models Support - User can configure multiple models for Watson cognitive service in workbench and compare them for selecting the best performing models.`

In case you want to use any open source or readily available models for your requirements, then this pattern which demonstrates `Model Evaluation Workbench` application should help you to evaluate the performance from various models(currently it supports <5 models).


# Links
* [**Natural Language Classifier**](https://console.bluemix.net/catalog/services/natural-language-classifier)
* [**IBM Visual Recognition Service**](https://www.ibm.com/cloud/watson-visual-recognition)
