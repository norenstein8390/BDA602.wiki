# Model Evaluations
I tested a total of 7 different types of models, each with four different train/test splits, for a total of 28 different unique combinations. I evaluated the models based on accuracy, precision, recall, F1 score, and Matthew's correlation coefficient. These were the top models based on each of these five metrics:

![Screen Shot 2022-12-17 at 5 35 16 PM](https://user-images.githubusercontent.com/89600324/208272910-449b858e-8fa0-4add-8251-b9c2647df332.png)

Stochastic gradient descent proved to be the best model, based on every metric used for evaluation. Each of the four train/test splits are represented here as well. I'm selecting the stochastic gradient descent model with a 40/60 train/test split as the "best" model based on it having the highest accuracy and highest Matthew's correlation coefficient. In my opinion, accuracy is ultimately what matters most since that represents how well we're doing at selecting the correct choice overall. This is easily the highest accuracy of the four choices too. Additionally, Matthew's correlation coefficient is "arguably the most best metric for binary classification problems" (https://towardsdatascience.com/matthews-correlation-coefficient-when-to-use-it-and-when-to-avoid-it-310b3c923f7e), and this model has the highest Matthew's correlation coefficient by far. Finally, this model has the best balance between accuracy, precision, recall, and F1 score. I do think that it's very interesting that a train/test split of 40/60 produced the best model, since I've never actually seen a training value below 50% in practice before. I'm not sure why this happened actually, but I do think it's interesting. 

# Conclusion
To conclude, my best performing model is stochastic gradient descent using a 40/60 train test split and the following features:

![Screen Shot 2022-12-17 at 5 52 20 PM](https://user-images.githubusercontent.com/89600324/208275935-f97f1e51-95f8-421d-89b9-c3a3004315e2.png)

The following evaluation metrics were obtained:  
* Accuracy = 0.555959
* Precision = 0.575955
* Recall = 0.575455
* F1 Score = 0.575705
* Matthew's Correlation Coefficient = 0.109991