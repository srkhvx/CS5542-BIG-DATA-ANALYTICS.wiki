I could not run the Show and Tell model provided by Ma'am and thus used my own project to generate the Caption for image included in the Project.

Thus the project works on Flickr8K images dataset.
It includes around 8 thousand images!

Following are the different stages in which the project runs.
**1. Features,**
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-3/feature%20extraction.PNG)

**2. Description,**
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-3/Descriptions.PNG)

**3. Train_model_sequential,**
**4. Load_test_data,**
**5. Tokenizer,**
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-3/Tokenizer.PNG)

**6. Caption_generation**
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-3/Captions%20Generation.PNG)

Above mentioned are the 6 main modules of my project and this has been implemented for 2 models, namely the VGG16 and the InceptionV3.


Now the Test image used was following:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-3/example1.jpg)

Since i used sequential training i generated 20 models instead of 1. And i did the same for Inception and VGG16 so i have a total of 40 models now.
Now i generated captions using all 40 models and got 40 captions.
Please see below!
[Captions generated!](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-3/Output%20of%2020%20Models.txt)

Now i tried Clustering on my Data Set Features file which contains the features extracted using VGG16 model. But it has been 2 days i am stuck on error.
Please see my code, i am certain that my code is alright but i have dependencies issue in my project which usually happens.
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-3/Cluster%20plot.PNG)
I have successfully reduced dimensions of my feature vectors for all the images and now i just have to plot them but getting issues in plotting.

I am getting following error.
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-3/error.PNG)