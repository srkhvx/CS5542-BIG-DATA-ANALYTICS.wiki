This Wiki is about **LAB ASSIGNMENT 2** and its results and codes.

I Used a **Flikr8K** data set and **created 5 Classes** from it namely

Please see screen shot of Flickr8K:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/flickr8K%20DataSet.PNG)

The Data set Contained **8k** images and thus Sequential Batch processing had to be done in order to train model.
Thus instead of training 1 model, my data set was divided into **20 subsets** and thus created **20 different models**.
Working on uniting them into 1.

**Features** were extracted from the image data set to form **feature.pkl** file on which model was to be trained.
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/Feature_extraction.PNG)

please see screen shot:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/Model_training.PNG)

We used _**VGG16 layer pretrained model**_ for this project.
Please see the Model:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/model.png)


Data **Cleaning and Tokenization** was done as below:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/DataCleaning%20and%20Tokenization.PNG)

Once the data was cleaned and tokenised it was saved into **Description.txt**
https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/descriptions.txt

Later a Tokenizer was created for the model.
https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/tokenizer.pkl

Below Code was then used to load the **20 models** and then generate 20 captions for a single image:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/Caption_generation%201.PNG)
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/Caption_generation%202.PNG)
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/Caption_generation%203.PNG)

Now an **Example Image** was taken for Caption Generation:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/example1.jpg)

**Following Captions were generated:**
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/Output%20of%2020%20Models.txt)

Below is the BLEU Score Calculated:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-2/BLEU.PNG)

Surfed alot, but could not find ROGUE, CIDr score help online. Please guide us in class just like you did for BLEU!