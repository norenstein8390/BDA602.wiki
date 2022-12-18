# Model Introduction
### Model Types
The models I tested are: 
* Decision Tree  
* Support Vector Machine
* Random Forest Classifier   
* Logistic Regression
* Gradient Boosting
* Stochastic Gradient Descent Classifier
* AdaBoost

I used scikit-learn for each of these models. With the exception of a random state at 123, I used the default parameters for each of these models. 

### Train/Test Split
The train/test splits I tested are:
* 80/20   
* 60/40   
* 40/60  
* 20/80  
 
The data was not shuffled before it was split since the order matters when dealing with time-related data. 