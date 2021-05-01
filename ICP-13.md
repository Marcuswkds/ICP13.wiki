In Class Programming on Autoencoder.

Marcus Wong Ken Ji

4/30/2021

Description of ICP: Learning how to add more hidden layers to autoencoder, predictions on test data and visualization of the reconstructed version of that test data using Matplotlib on both the autoencoder and denoisening autoencoder, plotting the loss and accuracy using the history object and visualizing the compressed version of the input data in the middle layer.

# Autoencoder.py.

I began by importing the appropriate libraries and modules. I then made some modifications and added to the source code that was given, such as adding one more hidden layer. Next, I changed the optimizer from the Adadelta optimizer to the Adam optimizer in order to get more accurate images. Then, I added code in order to predict the images, and also plotted the Accuracy and Loss models using Matplotlib. I also trained the model using 50 epochs. After running the code, I was able to obtain an accuracy of 0.0302 and a loss of 0.2744. The image produced is very accurate to the source.

Autoencoder Code.

![image](https://user-images.githubusercontent.com/72952948/116770696-252cfe80-aa0b-11eb-8c4e-758af48b54d4.png)
![image](https://user-images.githubusercontent.com/72952948/116770714-40980980-aa0b-11eb-8779-60953bd65bb5.png)
![image](https://user-images.githubusercontent.com/72952948/116770723-573e6080-aa0b-11eb-8151-0747d450b0a6.png)


Autoencoder Output, Image Prediction, Accuracy and Loss Models.

![image](https://user-images.githubusercontent.com/72952948/116770365-e7c77180-aa08-11eb-86ce-82f68733a62c.png)
![image](https://user-images.githubusercontent.com/72952948/116770353-d1211a80-aa08-11eb-8d09-0b9c05d5767d.png)
![image](https://user-images.githubusercontent.com/72952948/116770370-f877e780-aa08-11eb-813e-67a7267c00f1.png)
![image](https://user-images.githubusercontent.com/72952948/116770374-03327c80-aa09-11eb-8eba-a8dc53b0774b.png)


# DenoiseningAutoencoder.py.

I repeated most of what I did for Autoencoder.py such as adding to the source code to make it run. I also added another hidden layer, changing the optimizer from Adadelta to Adam for more accurate images, and also trained the model for 50 epochs. After running the program, I was able to obtain an accuracy of 0.0206 and a loss of 0.2893. After removing the noise, the image produced was very accurate to the source image.

DenoiseningAutoencoder Code.

![image](https://user-images.githubusercontent.com/72952948/116770483-f3676800-aa09-11eb-8cfa-60ae0de1395d.png)
![image](https://user-images.githubusercontent.com/72952948/116770498-1265fa00-aa0a-11eb-9856-4b51367504a7.png)
![image](https://user-images.githubusercontent.com/72952948/116770552-725ca080-aa0a-11eb-9e64-31d54b8db718.png)


DenoiseningAutoencoder Output, Image Prediction, Accuracy and Loss Models.\

![image](https://user-images.githubusercontent.com/72952948/116770627-db441880-aa0a-11eb-8e94-546ed9528d52.png)
![image](https://user-images.githubusercontent.com/72952948/116770579-a59f2f80-aa0a-11eb-8809-9f770ed815a4.png)
![image](https://user-images.githubusercontent.com/72952948/116770587-bea7e080-aa0a-11eb-93f1-e8edfd92b147.png)
![image](https://user-images.githubusercontent.com/72952948/116770591-c7001b80-aa0a-11eb-8640-82e200e2be57.png)


Video Link: https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=8cedc8d7-94b7-4248-9819-ad1b0049c789

# Conclusion

This week I was able to learn more about how to add more hidden layers to autoencoder, predictions on test data and visualization of the reconstructed version of that test data using Matplotlib on both the autoencoder and denoisening autoencoder, plotting the loss and accuracy using the history object and visualizing the compressed version of the input data in the middle layer.