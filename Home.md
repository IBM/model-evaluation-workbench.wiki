Welcome to the model-evaluation-workbench wiki!
# Short Name

Cognitive Model Evaluation

# Short Description

Compare different Watson cognitive service models and selecting the threshold and best-performing machine learning model.
Not all model performs the same. This pattern is to evaluate which model can be performed better.

# Offering Type

Artificial Intelligence

# Introduction

Machine learning models are algorithms that are trained for a particular set of data. E.g. y = mx + c is an algorithm, whereas y = 2x + 3 is a model. You provide input to a model and it gives a response.
In machine learning world numerous models are being created for achieving a specific task. With so many models available, how can one decide which model to use? Which model is performing better? What are the various performance parameters for different models? This code pattern shows you a way to compare Watson Cognitive services models so as to decide which model performs better for a particular set of data. It provides user a platform to configure models, provide input data, execute and prepare performance evaluation statistics such as [confusion matrix](https://en.wikipedia.org/wiki/Confusion_matrix) and [ROC curve](https://en.wikipedia.org/wiki/Receiver_operating_characteristic).

After going through this code pattern, you should be able to:
- Create and deploy Watson services models
- Configure model evaluation workbench to compare specific models and provide and test data.
- Understand model evaluation parameters and know which model best suits your needs.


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
* [Java Liberty Run Time](https://console.bluemix.net/docs/runtimes/liberty/index.html#liberty_runtime)
* [Natural Language Classifier](https://console.bluemix.net/catalog/services/natural-language-classifier)
* [Natural Language Understanding](https://console.bluemix.net/catalog/services/natural-language-understanding)
* [Watson Assistant](https://console.bluemix.net/catalog/services/watson-assistant-formerly-conversation)


# Featured technologies
* [Liberty for Java](https://console.bluemix.net/docs/runtimes/liberty/index.html#liberty_runtime): Develop, deploy, and scale Java web apps with ease. IBM WebSphere Liberty Profile is a highly composable, ultra-fast, ultra-light profile of IBM WebSphere Application Server designed for the cloud.
* [Aritificial Intilligence](https://www.computerworld.com/article/2906336/emerging-technology/what-is-artificial-intelligence.html): Intelligence demonstrated by machines, in contrast to the natural intelligence displayed by humans.

# Blog

Cognitive models are widely developed and are available as an open source to consume. Now, the question is which model is going to be the right fit for your requirement.
The code pattern hosted at [showcases](https://github.com/IBM/model-evaluation-workbench) demonstrates to Compare different Watson cognitive service models and selecting the threshold and best-performing machine learning model.

In machine learning world numerous models are being created for achieving a specific task. With so many models available, how can one decide which model to use? Which model is performing better? What are the various performance parameters for different models? This code pattern shows you a way to compare Watson Cognitive services models so as to decide which model performs better for a particular set of data. It provides user a platform to configure models, provide input data, execute and prepare performance evaluation statistics such as [confusion matrix](https://en.wikipedia.org/wiki/Confusion_matrix) and [ROC curve](https://en.wikipedia.org/wiki/Receiver_operating_characteristic).

After going through this code pattern, you should be able to:
- Create and deploy Watson services models
- Configure model evaluation workbench to compare specific models and provide and test data.
- Understand model evaluation parameters and know which model best suits your needs.



# Links
* [**Natural Language Classifier**](https://console.bluemix.net/catalog/services/natural-language-classifier)
* [**IBM Visual Recognition Service**](https://www.ibm.com/cloud/watson-visual-recognition)
