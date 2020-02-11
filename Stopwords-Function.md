# Stopwords Function
## Overview
The Stopwords Function removes English stop words from a tweet.
## Overview
* It takes a pandas dataframe as input.
*  It tokenises the sentences according to the definition in function 6.
* It removes all stop words in the tokenised list. The stopwords are defined in the given stopwords_dict variable.
* The resulting tokenised list is placed in a column named "Without Stop Words".
* The function modifies the input dataframe.
* The function returns the modified dataframe.