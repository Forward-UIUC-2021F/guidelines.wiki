Include a brief summary of your module here. For example: this module is responsible for classifying pieces of text into a field using a neural network on top of BERT. 

## Functional Design 
Describe all functions / classes that will be available to users of your module. You can think of it like creating documentation comments for the functions of your package. Be sure to also include a short description of what task your function is responsible for it is not appropriate. You simply need to provide the outline of what your function will input and output. You do not need to write the pseudo code of your function body. 

* Takes as input a single string representing a document and outputs confidence scores for each possible class / field in a dictionary
```python
    def classify_doc(doc):
        ... 
        return { 'cs': cs_score, 'math': math_score, ..., 'chemistry': chemistry_score }
```

* Outputs the weights as a numpy array of shape `(num_classes, num_features)` of the trained neural network 
```python
    def get_nn_weights():
        ...
        return W
```


## Algorithmic Design 
A detailed description of all different components and models that you will be using to achieve your task. We generate vector representations for each document using BERT, we then train a simple, single-layer fully connected neural network using the documents and labels from the training set.

First, we select a set of labeled text documents `d_1, d_2, …, d_N` from the arxiv dataset available on Kaggle. The documents are randomly partitioned into two sets for training and testing. We use the BERT language model's output as the input to the neural network. Only the weights of the neural network are modified during training. 

After training, we run the trained model to classify the test documents into one of the classes in C. Below is a picture of the architecture of the module. The diagram below was constructed using draw.io 



![design architecture](https://github.com/Forward-UIUC-2021F/guidelines/blob/main/template_diagrams/sample-design.png)









## References: 
include links related to datasets and papers describing any of the methodologies models you used. E.g. 

* Dataset: https://www.kaggle.com/Cornell-University/arxiv 
* BERT paper: Jacob Devlin, Ming-Wei Chang, Kenton Lee, & Kristina Toutanova. (2019). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.
