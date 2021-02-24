#  Machine Learning Tutorial
**Machine Learning**, as a tool for **Artificial Intelligence**, is one of the most widely adopted scientific fields. A considerable amount of literature has been published on Machine Learning. The purpose of this project is to provide the most important aspects of Machine Learning by presenting a series of simple and yet comprehensive tutorials using Python as programming language. In this project, we built our tutorials using many different well-known Machine Learning frameworks such as Scikit-learn. In this project you will learn:
* What is the definition of Machine Learning?
* When it started and what is the trending evolution?
* What are the Machine Learning categories and subcategories?
* What are the mostly used Machine Learning algorithms and how to implement them?

We will be using [Jupyter Notebook](https://jupyter.org/) to run the machine learning programs. We will be using [conda environment](https://docs.anaconda.com/anaconda/navigator/) for setting the environment and running our programs. The various algorithms and its implementation using conda environment will be covered in second part of the tutorial.

## Machine Learning Overview
Machine Learning (ML) is basically that field of computer science with the help of which computer systems can provide sense to data in much the same way as human beings do. In simple words, ML is a type of artificial intelligence that extract patterns out of raw data by using an algorithm or method. The key focus of ML is to allow computer systems to learn from experience without being explicitly programmed or human intervention.

### Why is machine learning important?
By using machine learning, organizations can **_complete tasks in less time and more efficiently_**. One example could be preprocessing a set of data for a future stage that requires human intervention. Tasks that would have previously required lots of user input can now be **_automated_** to some degree. The saved resources can then be put towards something else that needs to be done. Beyond task automation, machine learning can be used to analyze large quantities of complex data to **_make predictions_**. Data analysis is an essential task for many businesses. For example, a company could analyze sales data to find out where profitable opportunities are or to find out where it risks losing money. Machine learning is also an important topic for research and continued development. Currently, machine learning still has a lot of limitations and isn’t close to replacing the need for a live person. Machine learning’s constant evolution could offer solutions for hard problems that might take up too many resources now to even consider. AI is the future of next generation.

### Who is using ML and why?
Machine learning models are expected to get better at prediction when supplied with more information. Nowadays, it is effortless to obtain large amounts of information that can be used to train very accurate models. The computers of today are also stronger than those available in the past and offer options such as cloud solutions and distributed processing to tackle hard machine learning problems. Many of these options are readily available to almost anyone can use machine learning. We can see examples of machine learning in _**self-driving cars, recommendation systems, linguistic analysis, credit scoring, and security**_ to name a few. _**Financial services**_ can use machine learning to provide insights about client data and to predict areas of risk. Government agencies with access to large quantities of data and an interest in streamlining or at least speeding up parts of their services can utilize machine learning. Health care providers with cabinets full of patient data can use _**machine learning to aid in diagnosis**_ as well as identifying health risks. Shopping services can use _**customers’ purchase histories**_ and machine learning techniques to make personalized _**recommendations**_ and gauge dangerous products. 

## Machine Learning Model
The following diagram represents a Machine Learning Model −

![ML Model](https://github.com/vasusridharan/IEEE/blob/Pictures/ML_Model.PNG)

Let us discuss them more in detail now −

### 1. Task(T) :
We may define the task T as the real-world problem to be solved. The problem can be In other words, it is called as the objective or problem statement, anything like finding best house price in a specific location or to find best marketing strategy etc. On the other hand, if we talk about machine learning, the definition of task is different because it is difficult to solve ML based tasks by conventional programming approach.

A task T is said to be a ML based task when it is based on the process and the system must follow for operating on data points. The examples of ML based tasks are Classification, Regression, Structured annotation, Clustering, Transcription etc. These can otherwise be called as [machine learning algorithms](https://medium.com/towards-artificial-intelligence/machine-learning-algorithms-for-beginners-with-python-code-examples-ml-19c6afd60daa).

### 2. Experience (E) :
Experience is the knowledge gained from data points provided to the algorithm or model. Once provided with the dataset, the model will run iteratively and will learn some inherent pattern. The learning thus acquired is called experience(E). Dataset means the inputs given to the machine learning model. Making an analogy with human learning, we can think of this situation as in which a human being is learning or gaining some experience from various attributes like situation, relationships etc. [Supervised learning](https://en.wikipedia.org/wiki/Supervised_learning), [unsupervised learning](https://en.wikipedia.org/wiki/Unsupervised_learning) and [reinforcement learning](https://en.wikipedia.org/wiki/Reinforcement_learning) are some ways to learn or gain experience. The experience gained by out ML model or algorithm will be used to solve the task T.

### 3. Performance (P) :
An ML algorithm is supposed to perform task and gain experience with the passage of time. The measure which tells whether ML algorithm is performing as per expectation or not is its performance (P). P is basically a quantitative metric that tells how a model is performing the task, T, using its experience, E. There are many metrics that help to understand the [ML performance](https://towardsdatascience.com/metrics-to-evaluate-your-machine-learning-algorithm-f10ba6e38234), such as accuracy score, F1 score, confusion matrix, precision, recall, sensitivity etc. 

Before going into machine learning algorithms, let us look at some challenges and points to remember while coding the ml algorithm.

**1. Quality of Data:** 
Having good-quality data for ML algorithms is one of the biggest challenges. Use of low-quality data leads to the problems related to data preprocessing and feature extraction. This will ultimately result to poor results. One has to have a good quality and amount of inputs relating to the problem statement to be supplied as input to the ML model.

**2. Lack of specialist persons:**
As ML technology is still in its infancy stage, availability of expert resources is a tough job.

**3. No clear objective for formulating business problems:**
Having no clear objective and well-defined goal for business problems is another key challenge for ML because this technology is not that mature yet. If we are not sure of what we are expecting as output for the machine learning model, it will be difficult to formulate it into a code.

**4. Issue of [overfitting](https://www.investopedia.com/terms/o/overfitting.asp) & [underfitting](https://www.datarobot.com/wiki/underfitting/):**
If the model is overfitting or underfitting, it cannot be represented well for the problem. This will be further covered while discussing about machine learning algorithms.

**5. Curse of [dimensionality](https://en.wikipedia.org/wiki/Curse_of_dimensionality):**
Another challenge ML model faces is too many features of data points. This can be a real hindrance.

Now you are ready to set up the environment required for running ML codes, which is explained in Tutorial 1 Conda Environment.

## Further Reading
* https://www.forbes.com/sites/bernardmarr/2016/02/19/a-short-history-of-machine-learning-every-manager-should-read/#15f4059615e7
* https://www.interactions.com/blog/technology/machine-learning-important/
* https://www.sas.com/en_us/insights/analytics/machine-learning.html
* https://www.simplilearn.com/what-is-machine-learning-and-why-it-matters-article