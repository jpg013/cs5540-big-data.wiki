# Principles of Big Data Management

### Team Members:
* Justin Graber
* Poonam Kankariya
* Vidhyullatha Kaza

## PROJECT PHASE 1
## Overview:
The initial phase of the project is focused on the collection of “Twitter” data. More than 100,000 tweets have been collected. The hashtags and URLs used in these tweets have been filtered through extraction using appropriate code. Along with the extraction, word count is performed identifying the number of times each of the hashtags and URLs are used within the tweets, highlighting the most and least popular data items. This creates a foundation for the data analysis to be done from the information collected and filtered. 

## Tasks Accomplished:
As a result of the completion of phase 1, we as a team accomplished the following tasks.
* Collected more than 100,000 tweets
* Filtered the hashtags and URLs present within the tweets collected
* Completed work count on the data extracted to identify the frequency of the occurrence of each individual data element

## Learning Outcome:
The work done in phase 1 helped us learn and understand the following processes.
* Collection of large amounts of data
* Screening of large amounts of data to extract feature specific information per business requirements
* Identification of frequency of the occurrence of data enabling the understanding of the content's popularity 

## Log Files:

Hashtag Logs:


URL Logs:



## Code Snippets:

### twitter_stream_api.py:

This part of the code enables the system to access the twitter API keys and tokens generated used to extract the tweets working along with tweet.py code.

![Twitter Stream API code part 1](https://github.com/jpg013/cs5540-big-data/blob/master/Images/TwitterStreamAPI_py1.JPG)

![Twitter Stream API code part 2](https://github.com/jpg013/cs5540-big-data/blob/master/Images/TwitterStreamAPI_py2.JPG)

### tweet.py:

This is the main part of the code that enables the user to obtain the information required from twitter by using the API keys and tokens used to extract the required information.

![Tweet code](https://github.com/jpg013/cs5540-big-data/blob/master/Images/Tweet_py.png)

### stream.py:

This code works mainly towards extracting the tweets using the keywords and the amount of data to be extracted. This also filters out the hashtags and URLs (required parameters or features) per the use case requirements.

![Stream code](https://github.com/jpg013/cs5540-big-data/blob/master/Images/Stream_py.png)

## Data Collection:

Hashtags Extracted:

![Hashtags collected](https://github.com/jpg013/cs5540-big-data/blob/master/Images/Hashtag_Logs.png)

URLs Extracted:

![URLs collected](https://github.com/jpg013/cs5540-big-data/blob/master/Images/URL_Logs.png)

## References:
