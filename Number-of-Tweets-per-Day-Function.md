# Number of Tweets per Day
## Overview
The Number of Tweets per Day Function calculates the number of tweets that were posted per day.
## Specifications
* It takes a pandas dataframe as input.
* It returns a new dataframe, grouped by day, with the number of tweets for that day.
* The index of the new dataframe is named Date, and the column of the new dataframe 'Tweets', corresponding to the date and number of tweets, respectively.
* The date is formated as yyyy-mm-dd, and is a datetime object.