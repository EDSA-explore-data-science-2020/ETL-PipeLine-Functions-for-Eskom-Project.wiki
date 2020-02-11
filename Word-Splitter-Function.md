# Word Splitter Function
## Overview
The Word Splitter Function splits the sentences in a dataframe's column into a list of the separate words. The created lists is placed in a column named 'Split Tweets' in the original dataframe. This is also known as tokenization.
## Specifications
* It takes a pandas dataframe as an input.
* The dataframe contains a column, named 'Tweets'.
* The function splits the sentences in the 'Tweets' into a list of seperate words, and places the result into a new column named 'Split Tweets'. The resulting words are all lowercase!
* The function modifies the input dataframe directly.
* The function returns the modified dataframe.