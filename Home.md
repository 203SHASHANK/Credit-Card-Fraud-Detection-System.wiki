# Welcome to the Credit-Card-Fraud-Detection-System wiki!

## EXISTING SYSTEMS
1) Various supervised and unsupervised learning techniques are utilized for credit card fraud detection.
2) Using Hidden Markov Models, the researchers tested the detection of credit card fraud and reported 80% accuracy.

## GAP IDENTIFIED
A better algorithm should be used to increase accuracy and success rates so that users are safeguarded against fraud.

## PROPOSED METHOD
ANN,RNN and GRU  are the methods I utilized.

## DATASET DESCRIPTION AND SIMPLE DATA
### a) Data Set Information: 
This is a simulated credit card transaction dataset containing legitimate and fraud transactions. It covers credit cards of customers doing transactions with a pool for buying essentials merchants. The provided dataset comprises of data from. The dataset consists of 284808 rows and 31 columns. They were used, one for training, one for validation and one for testing.
The Dataset available on Kaggle.

### b) Attribute Information:
This research employed a binary variable, default payment (Yes = 1, No = 0), as the response variable. This study reviewed the literature and used the following 23 variables as explanatory variables:
V1: Amount of the given credit (NT dollar): it includes both the individual consumer credit and his/her family (supplementary) credit.
V2: Gender (1 = male; 2 = female).
V3: Education (1 = graduate school; 2 = university; 3 = high school; 4 = others).
V4: Marital status (1 = married; 2 = single; 3 = others).
V5: Age (year).
V6 - V11: History of past payment. We tracked the past monthly payment records (from April to September, 2005) as follows: V6 = the repayment status in September, 2005; V7 = the repayment status in August, 2005; . . .;V11 = the repayment status in April, 2005. The measurement scale for the repayment status is: -1 = pay duly; 1 = payment delay for one month; 2 = payment delay for two months; . . .; 8 = payment delay for eight months; 9 = payment delay for nine months and above.
V12-V17: Amount of bill statement (NT dollar). V12 = amount of bill statement in September, 2005; V13 = amount of bill statement in August, 2005; . . .; V17 = amount of bill statement in April, 2005.
V18-V28: Amount of previous payment (NT dollar). V18 = amount paid in September, 2005; V19 = amount paid in August, 2005; . . .;V23 = amount paid in April, 2005.



### ANN-
The artificial neural network (ANN) assimilates data in the same way the human brain processes information.


### RNN-
A recurrent neural network (RNN) is a type of artificial neural network which uses sequential data or time series data.	

### KNN- 
K-NN algorithm assumes the similarity between the new case/data and available cases and put the new case into the category that is most similar to the available categories.

### GRU-
The Gated Recurrent Unit (GRU) is a type of Recurrent Neural Network (RNN) that, in certain cases, has advantages over long short term memory (LSTM). GRU uses less memory and is faster than LSTM, however, LSTM is more accurate when using datasets with longer sequences.

### LSTM-
Long Short Term Memory networks – usually just called “LSTMs” – are a special kind of RNN, capable of learning long-term dependencies.

### SMOTE-
SMOTE is a machine learning technique that solves problems that occur when using an** imbalanced data set**.

## EXPERIMENTAL RESULTS

## CLASSIFIER	## ACCURACY SCORE(%)	## PRECISION(%)
		
## ANN	_99.87	34.30_
## RNN	_96.93	69.34_
## GRU	_99.9	35.60_


## RESULTS AND DISCUSSION

* After carrying out the experimental results carefully , we find out that the GRU classifer has the most accuracy score of  99.9% whereas RNN has the least accuracy score of 96.93% ,also ANN classifier has 99.87% score.
* As far as precision is concerned , RNN comes out to be most précised with 69.34% precision, GRU having 35.60% precision, and ANN having least precision of 34.30%  .


# CONCLUSION AND FUTURE WORK
1. In this paper, we present a comparative study of three fraud detection methods based on credit card (ANN,RNN and GRU). Sensitivity, Specificity, accuracy and error rate are used to evaluate the performance for the proposed system. By comparing all these methods, found that GRU classifier is better than neural networks like ANN and RNN, As the accuracy of GRU is 99.9% and ANN and RNN has 99.87% and 96.93% respectively . The main objective of this paper is to review methodology of different detection methods based on credit card.
1. All these techniques of credit card fraud detection discussed in this survey paper, have its own weaknesses as well as strengths. Thus, this survey enables us to build a hybrid approach for developing some effective algorithms which can perform well for the classification problem with variable misclassification costs and with higher accuracy.





