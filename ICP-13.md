In Class Programming on Text Prediction using saved models.

Marcus Wong Ken Ji

4/23/2021

Description of ICP: Learning how to save and utilize saved model to predict new text data, apply GridSearchCV on source codes, and applying code on spam dataset to observe accuracies.

# Question 1.

I began by importing the appropriate libraries and modules. In order to compare the performance, I added some code to make the given source code run such as creating the model needed for the text prediction. Using the saved model, the emotion for the input text is predicted, using guidelines such as positive, negative and neutral. After running the code, I was able to obtain an accuracy score of 0.6764962673187256 and a loss of 0.7506994009017944. The prediction for the input text “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump” was also accurate as it conveyed a positive emotion.
Question 1 Code.

![image](https://user-images.githubusercontent.com/72952948/115948033-4f257480-a491-11eb-8cdf-0b0980fdaf73.png)
![image](https://user-images.githubusercontent.com/72952948/115948061-6b291600-a491-11eb-87b7-60372c7ada08.png)
![image](https://user-images.githubusercontent.com/72952948/115948075-809e4000-a491-11eb-82fb-3d49aaa283f3.png)


Question 1 Output.

![image](https://user-images.githubusercontent.com/72952948/115948089-9449a680-a491-11eb-9d65-ecfeda1ec35f.png)


# Question 2.

For Question 2, I repeated most of what I did in question 1 such as adding to the source code to make it run. However, I also applied the GridSearchCV on the source code in order to observe the changes. After running the code, I was able to obtain an accuracy score of 0.6475 and a loss of 0.8221. The best was using a batch size of 32 with 2 epochs, yielding an accuracy of 0.680834 after using the GridSearchCV.
Question 2 Code.

![image](https://user-images.githubusercontent.com/72952948/115948211-687af080-a492-11eb-9fe0-938fd0491441.png)
![image](https://user-images.githubusercontent.com/72952948/115948276-e212de80-a492-11eb-97bb-2dcaec6b5188.png)

Question 2 Output.

![image](https://user-images.githubusercontent.com/72952948/115948321-3ddd6780-a493-11eb-8f2a-ad9a8bfeab9d.png)

# Question 3.

For Question 3, I repeated the steps in questions 1 and 2, but applied the source code on a different dataset, which was the spam.csv file. After running the code I was able to obtain an accuracy score of 79.01%. There were 4 out of 4 correct predictions.

Question 3 Code.

![image](https://user-images.githubusercontent.com/72952948/115948341-79783180-a493-11eb-8afe-54b14b4ec47c.png)
![image](https://user-images.githubusercontent.com/72952948/115948355-8c8b0180-a493-11eb-8846-1ebeff73b513.png)

Question 3 Output.

![image](https://user-images.githubusercontent.com/72952948/115948375-a298c200-a493-11eb-9694-91a3a268e451.png)


Video Link: https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=27f8d909-9449-49a7-af3d-ad14004aa212

# Conclusion

This week I was able to learn more about the how to use saved models for accurate text prediction, applying the GridSearchCV on source code and was also able to lean about the differences between FNN and RNN.