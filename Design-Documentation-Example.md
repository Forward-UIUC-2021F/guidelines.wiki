## Example Module Name (e.g. CS Paper Field Classifier)

### Input: 
Describe the input here (using mathematical notation and variables where appropriate). For example, a set of text documents d_1, d_2, …, d_N each consisting of a sequence of words (w_1, w_2, …, w_l), and a set of classes C. The documents are partitioned into two sets, for training and testing. We will also have class labels for the training document set 

D_train = {d_1, d_2, …, d_n }, 	L_train = {c_1, c_2, c}
D_test = {d_1, d_2, …, d_m } 
C = {1, 2, …, h }

Inp = (D_train, L_train, D_test, C)

* Dataset: 
Include what specific dataset you will use here (e.g. dataset of arxiv cs papers from Kaggle).

### Output: 
Similar to the input section, a detailed description of the output. For example a class, c_i, for each document from our input from C 

Out = {c_1, c_2, …, c_m } 	where c_i from C 


### Methodology: 
A detailed description of all different components and models that you will be using to achieve your task. We generate vector representations for each document using BERT, we then train a simple,single-layer  fully connected neural network using the documents and labels from the training set.

After training, we evaluate the model and use it to classify the test documents into one of the classes in C. Below is a picture of the architecture of the described module. The diagram below was constructed using draw.io 



![design architecture](https://github.com/Forward-UIUC-2021F/guidelines/blob/main/wiki_images/sample-design.png)









### References: 
include links related to datasets and papers describing any of the methodologies models you used. E.g. 

* Dataset: https://www.kaggle.com/Cornell-University/arxiv 
* BERT paper: Jacob Devlin, Ming-Wei Chang, Kenton Lee, & Kristina Toutanova. (2019). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.
