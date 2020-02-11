# Municipality & Hashtags Detector
## Overview
The Municipality & Hashtags Detector takes in a pandas dataframe and returns a modified dataframe that includes two new columns that contain information about the municipality and hashtag of the tweet.
## Specifications
* The function takes a pandas dataframe as input.
* It extracts the municipality from a tweet using the given mun_dict dictonary, and inserts the result into a new column named 'municipality' in the same dataframe.
* It uses the entry np.nan when a municipality is not found.
* It extracts a list of hashtags from a tweet into a new column named 'hashtags' in the same dataframe.
* It uses the entry np.nan when no hashtags are found.