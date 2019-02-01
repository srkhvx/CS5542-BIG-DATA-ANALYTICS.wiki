ICP 2 was to **Write a spark program to group the words in a given text file based on their starting letters.**

I wrote the following code:
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP2/Source%20Code%20of%20Segmentation%20by%201st%20letter.png)
`import org.apache.spark.{SparkContext, SparkConf}

/**
  * Created by Shah Rukh Khan on 31-Jan-2019.
  */
object Segmentation_ICP2 {

  def main(args: Array[String]) {

    System.setProperty("hadoop.home.dir","D:\\winutils");

    val sparkConf = new SparkConf().setAppName("SparkFirstChar").setMaster("local[*]")

    val sc=new SparkContext(sparkConf)
    val input=sc.textFile("input.txt")
    val splitted=input.flatMap(line=>{line.split(" ")}).groupBy(word=>word.charAt(0))
    splitted.foreach(println(_))

  }
}`

**winutils**
These were imported so that we are able to use extra window utilities per requirement

**setMaster("local[*]")**
Since we are using only one node that is why we used the local[*]

**input=sc.textFile("input.txt")**
here we take the data from input.txt file which we later use to group the words by their first charachter
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP2/Input.png)

**splitted=input.flatMap(line=>{line.split(" ")}).groupBy(word=>word.charAt(0))**
This line does the main work, it takes the input and converts it to one dimensional data and then splits the strings into words. it than groups all the words into separate bins based on same first character.

**splitted.foreach(println(_))**
This function just than prints the end output line by line
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP2/Output.png)


**FURTHERMORE**
Instructor asked us to show the successful running of the source code given to us in the lecture.
![](https://github.com/srkhvx/CS5542-BIG-DATA-ANALYTICS/blob/ICP2/Source%20Code%20of%20Segmentation%20by%201st%20letter.png)