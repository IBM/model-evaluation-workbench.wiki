Welcome to the model-evaluation-workbench wiki!
# Short Name

Cognitive Model Evaluation

# Short Description

Compare different Watson cognitive service models and selecting the threshold and best-performing machine learning model.
Not all model performs the same. This pattern is to evaluate which model can be performed better.

# Offering Type

Artificial Intelligence

# Introduction

This code pattern details about the Watson Model Evaluation Workbench which provides user a platform to configure, execute and test user's cognitive model for tools supported Watson cognitive services, prepare performance evaluation data and calculate performance statistics such as confusion matrix and ROC curve. Finally, one can choose the best performing model.

# Author

By Naveen Sharma15/India/IBM, Mohammad Arshad5/India/IBM, [Muralidhar Chavan](https://www.linkedin.com/in/muralidhar-chavan-3335b638/), [Srikanth Manne](srikanth.manne@in.ibm.com)

# Code

* https://github.com/IBM/model-evaluation-workbench

# Demo

* N/A

# Video

* Will be uploaded soon

# Overview

Cognitive models are branching out across numerous fields, and to evaluate these models is always a little challenge when you have multiple models in front of you to choose from. 
This code pattern details about the Watson Model Evaluation Workbench which provides user a platform to configure, execute and test user's cognitive model for tools supported Watson cognitive services, prepare performance evaluation data and calculate performance statistics such as confusion matrix and ROC curve.

By the end of this code pattern reading, one will be able to compare different Watson cognitive service models and selecting the threshold and best-performing machine learning model.

We will use Java, Watson Cognitive models(Natural Language Classifier). 



# Flow

![WKSCreateProject](https://github.com/IBM/model-evaluation-workbench/blob/master/Images/Reference_Architecture.png)


1.User uses the client device(mobile, tablets, etc.,) to access the application.
2. Client Invokes the URL.
3. Parsing Input test data.
4. Invoke adapter which calls the Cognitive service models(NLC, NLU, etc.,)
5. Parsing the Cognitive model service configuration.
6. Connect to Cognitive model services.
7. Gets response from Cognitie services.
8. Compares Input data with cognitive model results and do performance evaluation(ROC Curve, etc.)
9. Performance analysis is shown on UI.
10. User consumes the performance analysis results.


# Included components
* [Java Liberty Run Time](https://console.bluemix.net/docs/runtimes/liberty/index.html#liberty_runtime)
* [Natural Language Classifier](https://console.bluemix.net/catalog/services/natural-language-classifier)
* [Natural Language Understanding](https://console.bluemix.net/catalog/services/natural-language-understanding)
* [Watson Assistant](https://console.bluemix.net/catalog/services/watson-assistant-formerly-conversation)


# Featured technologies
* [Liberty for Java](https://console.bluemix.net/docs/runtimes/liberty/index.html#liberty_runtime): Develop, deploy, and scale Java web apps with ease. IBM WebSphere Liberty Profile is a highly composable, ultra-fast, ultra-light profile of IBM WebSphere Application Server designed for the cloud.
* [Aritificial Intilligence](https://www.computerworld.com/article/2906336/emerging-technology/what-is-artificial-intelligence.html): Intelligence demonstrated by machines, in contrast to the natural intelligence displayed by humans.

# Blog

Cognitive models are widely developed and are available as an open source to consume. Now, the question is which model is going to be the right fit for your requirement.

The code pattern hosted at https://github.com/IBM/model-evaluation-workbenchshowcases demonstrates to Compare different Watson cognitive service models and selecting the threshold and best-performing machine learning model.


# Links
* [**Natural Language Classifier**](https://console.bluemix.net/catalog/services/natural-language-classifier)
* [**Watson Studio**](https://www.ibm.com/cloud/watson-studio)
* [**Object Storage**](https://www.ibm.com/cloud/watson-studio)
* [**IBM Visual Recognition Service**](https://www.ibm.com/cloud/watson-visual-recognition)
