Welcome to the model-evaluation-workbench wiki!
# Short Name

Cognitive Model Evaluation

# Short Description

Compare different Watson cognitive service models and selecting the best-performing machine learning model.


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

This code pattern details about Watson cognitive service models performance evaluation. 
Watson Model Evaluation Workbench application helps user a platform to configure, execute and test user's cognitive model for tools supported Watson cognitive services, prepare performance evaluation data and calculate performance statistics such as confusion matrix and ROC curve.
Not all model performs the same. This pattern is to evaluate which model can be performed better.

By the end of this code pattern reading, one will be able to compare different Watson cognitive service models and selecting the threshold and best-performing machine learning model.


We will use Java, Watson Cognitive models(Natural Language Classifier). 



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

The code pattern hosted at [showcases](https://github.com/IBM/model-evaluation-workbench) demonstrates to Compare different Watson cognitive service models and selecting the threshold and best-performing machine learning model.

After going through this code pattern, you should be able to:
- Create and deploy Watson services models
- Configure model evaluation workbench to compare specific models and provide and test data.
- Understand model evaluation parameters and know which model best suits your needs.

IBM Cognitive services such as Watson Natural Language Classifier, which are used in this code pattern, provide features such as

* Natural Language Classifier can help your application understand the language of short texts and make predictions about how to handle them. A classifier learns from your example data and then can return information for texts that it is not trained on.
You can use Natural Language Classifier in many different applications and industries. Here are some examples:
    - Banking and finance 
    - Higher Education and Government
    - E-commerce and Retail
    - Services: Categorize service queries, messages, and responses to help address problems 
    - Social media: Organize tweets, email, posts, and shares into categories or themes.
    - Talent solutions: Analyze resumés and applications to derive deeper meaning.

In case you want to use any open source or readily available models to your requirements, then this pattern which demonstrates `Model Evaluation Workbench` application should help you to evaluate the performance from various models(currently it supports <5 models).


# Links
* [**Natural Language Classifier**](https://console.bluemix.net/catalog/services/natural-language-classifier)
* [**IBM Visual Recognition Service**](https://www.ibm.com/cloud/watson-visual-recognition)
