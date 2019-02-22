This Wiki is about **LAB ASSIGNMENT 1** and its results and codes.

I Used a **Flikr8K** data set and **created 5 Classes** from it namely

Please see screen shot of Flickr8K:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/flickr8K%20DataSet.PNG)

**5 Classes:**

*** Sports**
*** Playing**
*** Flower**
*** Men**
*** Dog**
Please see Screen Shot below:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/classes.PNG)

The process went somewhat like this:
****1)** Text Cleaning:**
we first cleaned the captions of all these Images by removing punctuation, stop words, making them lower case and by 
**stemming the words:**
Code:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/removing%20punctuation%20and%20stemming.PNG)

Please see screen shot:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-/removing%20punctuation%20and%20stemming%20output.PNG)

**2)** These captions were stored in a Description text containing Image name and caption.
Furthermore when we used classification for the classes creation i also kept a list of images of different classes and their captions in separate text files so later it can be easier to navigate.
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/Descriptions%20and%20Captions.PNG)

Description.txt :
[Description.txt](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/Description.txt)

**3)** Now once text was cleaned, we had to create our own small data base:
we created five classes. I started of by using one word for condition but found out that too much rubbish images were going in, example a dog image was in the mens folder. So i had to refine the search:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/multiple%20condition.PNG)

This way we got out **5 classes**. These classes still contain mixed pictures but it is alot better than the previous data.
**SPORTS: 449 images**
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/sportd.PNG)

**PLAYING: 585 images**
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/playing.PNG)

**MEN: 3986 images**
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/men.PNG)

**FLOWER: 113 images**
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/flowers.PNG)

**DOG: 2482 images**
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/dogs.PNG)


3rd TASK WAS APPLYING SIFT on SAMPLE IMAGES:
Please see code below:
[SIFT CODE](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/sifting_basic.py)

SIFT ON IMAGE:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/LAB-ASSIGNMENT-1/sift_keypoints.jpg)

All other codes have been shared in the Github, Please download and use as per requirement but please cite the repository for credit.
Regards and Best of luck!