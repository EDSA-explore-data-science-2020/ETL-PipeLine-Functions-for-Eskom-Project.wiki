# Welcome to Eskom-Analyse-Functions!
![](https://github.com/EDSA-explore-data-science-2020/Eskom-Analyse-Functions-/blob/master/images/Team-Work-Smalll-1024x300.png)

## Intro
**Functions** are important in reducing the replication of code as well as giving the user the functionality of getting an ouput on varying inputs.
all the 7 functions We wrote all use **Eskom** data/variables.

## These functions are as follows:

| FUNCTIONS | INPUTS | OUTPUT |
| :--------------|:-------------:| :-----:|
|Metric Dictionary    | List:  Datetime | List:  Date |
|Five Number Summary Dictionary| List:  integers / Float|  dictionary: (max,min,Q1,Q2,Q3)  |
|Date Parser   |   List:  Datetime | List:  Date Strings |
|Number of Tweets per Day   |   DataFrame:  Tweets | DataFrame: # of tweets/day |
|Hashtag & Municipality Remover   |    DataFrame:  Tweets | DataFrame: adds columns Hashtag & Municipality |
|Words Splitter   |    DataFrame:  Tweets | DataFrame: adds column Splitted tweet  
|Stop words Remover   |   DataFrame:  Tweets | DataFrame: adds column Tweets without stop words| 

---
## How To Contribute to the Eskom-Analyse-Functions Package
Clone:
Run the following on gitbash, cmd,Powershell, Mac, or linux terminal:
```git
git clone https://github.com/EDSA-explore-data-science-2020/Eskom-Analyse-Functions-.git
```
## Package Dependencies:
1. Python version **3.8.1** (December 18, 2020) and above
2. Pip Version **20.0.0** (January 21, 2020) and above
3. Pandas Version  **1.0.0** (January 29, 2020) and above
4. Numpy Version  **1.18.1** (January 06, 2020) and above
---
## How To Install
copy the following command(s) and paste to your windows, Mac or linux Terminal:
```python
pip install git+https://github.com/EDSA-explore-data-science-2020/Eskom-Analyse-Functions-
```
for colab users:
```python
!pip install git+https://github.com/EDSA-explore-data-science-2020/Eskom-Analyse-Functions-
```
for Jupyter NoteBook users:
```python
pip install git+https://github.com/EDSA-explore-data-science-2020/Eskom-Analyse-Functions-
```
## How To Install Upgraded version

copy the following command(s) and paste to your windows, Mac or linux Terminal:
```python
pip install --upgrades git+https://github.com/EDSA-explore-data-science-2020/Eskom-Analyse-Functions-
```
for colab users:
```python
!pip install --upgrades git+https://github.com/EDSA-explore-data-science-2020/Eskom-Analyse-Functions-
```
for Jupyter NoteBook users:
```python
pip install --upgrades git+https://github.com/EDSA-explore-data-science-2020/Eskom-Analyse-Functions-
```

## How To Use the Package
import:
```python
from analysefunctions import analyse
```
using the functions:
```python
analyse.date_parser(dates)                                  # Date is a datetime list  

analyse.dictionary_of_metrics(items)                        # items is a list of ...

analyse.five_num_summary(items)                             # items is a list of ...

analyse.extract_municipality_hashtags(dataframe)            # dataframe of tweets & municipality dictioonary **(optional)**: to add two new columns of municipality & hashtags

analyse.word_splitter(dataframe)                            # dataframe of tweets: to add a column of tweets splitted

analyse.number_of_tweets_per_day(dataframe)                 # dataframe of tweets: to count the number of tweets per day

analyse.stop_words_remover(dataframe, dict_of_stopwords)    # dataframe of tweets & dictionary of stop words **(optional)** to be removed: adds a column of splitted words without stop words
```

## License 🔢 

 [MIT License ](https://github.com/EDSA-explore-data-science-2020/Eskom-Analyse-Functions-/blob/master/LICENSE)
 
 ## Credits 🥇 

 -  [EXPLORE DATA SCIENCE ACADEMY](https://explore-datascience.net/)
 - If you feel left out, let us know! so we can acknowledge your inputs 🥇 