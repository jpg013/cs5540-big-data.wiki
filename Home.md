# Principles of Big Data Management

### Team Members:
* Justin Graber
* Poonam Kankariya
* Vidyullatha Kaza

## PROJECT PHASE 1
## Overview:
The initial phase of the project is focused on the collection of “Twitter” data. More than 100,000 tweets have been collected. The hashtags and URLs used in these tweets have been filtered through extraction using appropriate code. Along with the extraction, word count is performed identifying the number of times each of the hashtags and URLs are used within the tweets, highlighting the most and least popular data items. This creates a foundation for the data analysis to be done from the information collected and filtered. 

## Tools Used:
Team members had Mac as well as Windows based machines to work off of. Virtual machine was used for Windows based machine, which it was not a need for Mac device. Language used for coding was "Python". Apache Hadoop was primarily used for data extraction and filtering of hashtags and URLs. Along with this, Apache Spark was also used when performing word count operation of the data gathered.

## Key Components:
* Number of tweets used (extracted)
  * 100,001
* Keywords used
  * trump
  * election 2019
  * mexico wall
  * immigration
  * h1b
  * obama
  * president
  * namo
  * america
  * great
  * India

## Tasks Accomplished:
As a result of the completion of phase 1, we as a team accomplished the following tasks.
* Generated API keys and tokens for twitter application to ensure access to tweets is possible for data extraction
* Collected more than 100,000 tweets
* Filtered the hashtags and URLs present within the tweets collected
* Completed work count on the data extracted to identify the frequency of the occurrence of each individual data element

## Log Files - Data Collection:
### Hashtags Extracted:

[Hashtags collected from tweets' log file](https://github.com/jpg013/cs5540-big-data/blob/master/hashtag.log)

![Hashtags collected](https://github.com/jpg013/cs5540-big-data/blob/master/Images/Hashtag_Logs.png)

### URLs Extracted:

[URLs collected from tweets' log file](https://github.com/jpg013/cs5540-big-data/blob/master/url.log)

![URLs collected](https://github.com/jpg013/cs5540-big-data/blob/master/Images/URL_Logs.png)

## Output - Word Count Information:

### Apache Hadoop:

[Apache Hadoop based log file for word count (map reduce)](https://github.com/jpg013/cs5540-big-data/blob/master/hadoop_word_count.log)

![Word count of data collected using Apache Hadooop](https://github.com/jpg013/cs5540-big-data/blob/master/Images/Hadoop_Word_Count.JPG)

### Apache Spark:

[Apache Spark based log file for word count](https://github.com/jpg013/cs5540-big-data/blob/master/spark_word_count.log)

![Word count of data collected using Apache Spark](https://github.com/jpg013/cs5540-big-data/blob/master/Images/Spark_Word_Count.JPG)

## Code Snippets:

### twitter_stream_api.py:

This part of the code enables the system to use the twitter API keys and tokens generated used to extract the tweets (data required) working in sync with stream.py and tweet.py codes.

![Twitter Stream API code part 1](https://github.com/jpg013/cs5540-big-data/blob/master/Images/TwitterStreamAPI_py1.JPG)

![Twitter Stream API code part 2](https://github.com/jpg013/cs5540-big-data/blob/master/Images/TwitterStreamAPI_py2.JPG)

### tweet.py:

This part of the code enables the user to parse the information required from twitter such as hashtags and URLs in the given use case. It enables the identification of the data that is being serached and return appropriate value for the same.

![Tweet code](https://github.com/jpg013/cs5540-big-data/blob/master/Images/Tweet_py.png)

### stream.py:

This code works mainly towards extracting the tweets using the keywords used and the amount of data identified to be extracted. This also filters out the hashtags and URLs (required parameters or features) per the use case requirements.

![Stream code](https://github.com/jpg013/cs5540-big-data/blob/master/Images/Stream_py.png)

## Learning Outcome:
The work done in phase 1 helped us learn and understand the following processes.
* Key initial component of data extract from any application requires generation of appropriate API keys to enable access to the information desired
* Collection of large amounts of data
* Screening of large amounts of data to extract feature specific information per business requirements
* Identification of frequency of the occurrence of data enabling the understanding of the content's popularity 

## References:
Below are some of the references used for installation of appropriate software/tools and other tasks as required.
* https://maxivak.com/setting-up-and-using-git-on-windows-and-ubuntu/#codesyntax_7
* https://blog.usejournal.com/hadoop-3-0-installation-on-ubuntu-18-04-step-by-step-pseudo-distributed-mode-2808f6b8e71f
* https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04
* https://github.com/jasonwilson88/BDProject