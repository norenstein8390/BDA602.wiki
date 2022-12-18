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

# Feature Selection
### Step 1 - Using all features (93 total)
My first goal was to use all the features so I could see which ones were correlated. As a reminder, here are all 93 features: 
<img width="812" alt="Screen Shot 2022-12-17 at 4 53 07 PM" src="https://user-images.githubusercontent.com/89600324/208271892-7aeff604-cf19-4d83-a808-ba55c98f957b.png">

The correlation matrix can be seen here: 
![Screen Shot 2022-12-17 at 4 54 08 PM](https://user-images.githubusercontent.com/89600324/208271909-248bf498-c13c-419c-9393-c5036539aba1.png)

Before eliminating features based on correlation though, I first removed any features with a p-value lower greater than 0.05. Then I got rid of any features that were highly correlated with others. For any given pair, I had a method to decide which feature to get rid of. I counted how many times each of the two features appeared in other pairs with correlation scores greater than 0.90. I'd then eliminate the feature that appeared in more pairs. If they appeared in the same number of pairs, I eliminated the one with the higher p-value. If FIP and wOBA were in a pair, I would keep those around since I felt more invested in them. 

Here is an example of a highly correlated pair (home starting pitcher pitches thrown vs away starting pitcher pitches thrown):
<img width="1359" alt="Screen Shot 2022-12-17 at 5 03 14 PM" src="https://user-images.githubusercontent.com/89600324/208272087-961e998a-7ff3-4c17-9fe2-66844571dffe.png">

Here is an example of a feature with a very high p-value (away starting pitcher strikeouts):
<img width="1421" alt="Screen Shot 2022-12-17 at 5 05 45 PM" src="https://user-images.githubusercontent.com/89600324/208272139-9d8d207d-c654-468b-8ffe-6849fe465b95.png">

The features removed based on p-value were: 

<img width="595" alt="Screen Shot 2022-12-17 at 5 08 28 PM" src="https://user-images.githubusercontent.com/89600324/208272204-313ed13c-58dd-4b9e-a5b4-0ed4654878fd.png">

The features removed based on correlation were:

<img width="595" alt="Screen Shot 2022-12-17 at 5 10 20 PM" src="https://user-images.githubusercontent.com/89600324/208272240-c211f540-2551-427b-8185-d4f1cbfa5662.png">

An interesting note is that all of the home starting pitching features have already been removed. This was surprising to me because I thought starting pitching features might have been some of the most important. I realize that I was not using the stats of the actual starting pitcher from that game, but I was still surprised regardless.

### Step 2 - Using remaining features, after eliminating correlations and high p-values (38 total)
The remaining features at this point are: 

<img width="813" alt="Screen Shot 2022-12-17 at 5 24 24 PM" src="https://user-images.githubusercontent.com/89600324/208272565-49dac94c-35da-4b16-b84b-26039f79044e.png">

My model had improved and so I decided to try removing some more features, this time based on MWR Weighted. I decided to use 0.000500 as the cutoff, and anything below that threshold would be removed

### Step 3 - Using remaining features, after eliminating low MWR values (18 total)
The remaining features at this point are:

<img width="814" alt="Screen Shot 2022-12-17 at 5 24 43 PM" src="https://user-images.githubusercontent.com/89600324/208272574-b9d7bbf1-dcb8-4335-875e-c956707e2763.png">

At this point, I had passed 0.55 accuracy and was happy with the model. I still wanted to try to improve it though by eliminating more features based on RF VarImp. However, the accuracy of my model decreased, and so I stuck with this set of 18 features. Results will be discussed in the Model Evaluations section. 






