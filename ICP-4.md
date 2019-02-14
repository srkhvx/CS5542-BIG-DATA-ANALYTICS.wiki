We ran the **CNN model** as give in the source code and **tweaked new changes**.
Please see below the actual changes in the code parameters and the out put of those changes.
Some gave Errors, others dropped the accuracy where as other tweaks really increased the value.

**Change 1:**
We increased the bias from **0.1 to 1.02**
We decrease the weight from **0.1 to 0.098**
as shown in picture below:
![changing weight and bias](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP-4/weight%20from%200.1%20to%200.098%20ad%201.002%20code.PNG)

Turns out that we have _**decrease in accuracy!**_
Came down from **0.94 to 0.88**
Now the results were as below:
![Results of Change in weight and bias](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP-4/weight%20from%200.1%20to%200.098%20ad%201.002%20result.PNG)


**Change 2:**
We now returned back the bias and weight to optimal 0.1 each.
Now changing the **Filter Size from 5x5 to 10x10** as shown below in the code
![Increased Filter Size](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP-4/increasin%20the%20filter%20size%20to%2010%20from%205%20code.PNG)

This change in filter size gave us less accuracy and also _took alot more time_ than with a 5x5 filter as shown below. Time taken with 10x10 is 130seconds where as it was 102 seconds with 5x5. Also _**accuracy reduced from .94 to .92!**_
![Increased filter size results](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP-4/increasin%20the%20filter%20size%20to%2010%20from%205%20result%20decrease%20in%20accuracy%20and%20increase%20in%20time.PNG)

**Change 3:**
Now i **increased feature size**. I literally **doubled** it from what was being used previously. Please see the code below for the increased feature size.
![Feature size increased](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP-4/Doubled%20the%20feature%20size%20from%2032%20to%2064%20and%2064%20to%20128.PNG)

This actually **increased the Model accuracy from .94 to .96** as shown in the results but it had a drawback.
turns out with increase in feature size we do get better accuracy but in doing so it becomes more resource intensive and takes alot more time.
Please see the results for this tweaked up code:
![Increased features result](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP-4/Doubled%20the%20feature%20size%20from%2032%20to%2064%20and%2064%20to%20128%20result%20but%20took%20more%20time.PNG)

**Change 4:**
Last but not least, I **increased the iteration size from 500 to 1000**, and it actually gave a better accuracy than the 500 iteration model.
Please see the result and iterations accuracy:
![Increase in iterations](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP-4/1000%20iterations.PNG)