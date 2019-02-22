# Principles of Big Data Management

### Team Members:
* Justin Graber
* Poonam Kankariya
* Vidyullatha Kaza

## PROJECT PHASE 1
## Overview:
The initial phase of the project is focused on the collection of “Twitter” data. More than 100,000 tweets have been collected. The hashtags and URLs used in these tweets have been filtered through extraction using appropriate code. Along with the extraction, word count is performed identifying the number of times each of the hashtags and URLs are used within the tweets, highlighting the most and least popular data items. This creates a foundation for the data analysis to be done from the information collected and filtered. 

## System Configuration:
Operating System: **Ubuntu 18.04.1 LTS**

Tools Used: **Hadoop 3.0.1**

Scripting Language: **Python 3**


## Tasks Accomplished:
As a result of the completion of phase 1, we as a team accomplished the following tasks.
* Before collection of tweets, it is mandatory to create a twitter account. Using this account we can create 4 keys - **Consumer Key, Consumer Secret Key, Access Token Key & Access Token Secret Key.** 
* Collected more than 100,000 tweets
* Filtered the hashtags and URLs present within the tweets collected
* Completed work count on the data extracted to identify the frequency of the occurrence of each individual data element

## Learning Outcome:
The work done in phase 1 helped us learn and understand the following processes.
* Collection of large amounts of data
* Screening of large amounts of data to extract feature specific information per business requirements
* Identification of frequency of the occurrence of data enabling the understanding of the content's popularity 

## Log Files - Data Collection:
### Hashtags Extracted:

[Hashtags collected from tweets' log file](https://github.com/jpg013/cs5540-big-data/blob/master/hashtag.log)

![Hashtags collected](https://github.com/jpg013/cs5540-big-data/blob/master/Images/Hashtag_Logs.png)

### URLs Extracted:

[URLs collected from tweets' log file](https://github.com/jpg013/cs5540-big-data/blob/master/url.log)

![URLs collected](https://github.com/jpg013/cs5540-big-data/blob/master/Images/URL_Logs.png)

## Word Count Information:

### Apache Hadoop:

Add log file for word count

Screen shot for word count using hadoop

### Apache Spark:

Add log file for word count

Screen shot for word count using spark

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

## References:
