### This page offers an overview of one workflow for data cleaning. This workflow is tailored to working with a social media corpus (Twitter), but could be adapted to SMS data, fan fiction, or other kinds of irregular romanized corpora. 

### Some elements of the workflow are highly specific to the particular dataset, and we recommend tailoring the regex formulas in this example workflow to the dataset being cleaned and analyzed.

## Narrowing scrapped dataset to romanized Urdu subset

The example dataset we worked with was obtained through SQL pulls from the Wharton-Annenberg Dataset of Historical Tweets, which represents about 1% of Twitter’s total volume since 2012 (our selection only includes tweets from post-2018 when this dataset began including non-roman tweets in it's collection. 

Our example dataset included tweets tagged with 23 different language tags. Based on observations in how this language tagging functioned, we recommend sorting by the tag to isolate certain sets of tweets and then used REGEXMATCH functions to further sort through subsets of data from multiple scripts, languages, and language codes.

The majority had an “ur” code, signaling the likelihood of Urdu language, with “en” (English) and “ar” (Arabic) also quite common. The other common codes were “fa” (Farsi), “hi” (Hindi), “in” (likely, Indonesian), with fewer but nonetheless significant amounts of the following: “tl” (Tagalog), “ps” (Pashto), “tr” (Turkish), and “und” (undetermined based on the text). There were negligible amounts of the following, many of which were clearly incorrect assessments: “ca” (Catalan), “ckb" (Sorani Kurdish), “cy” (Welsh), “de” (German), “es” (Spanish), “et” (Estonian), “fr” (French), “is” (Icelandic), “lv” (Latvian), “nl” (Dutch), “no” (Norwegian), “pl” (Polish), “sl” (Slovenian). 


### Sorting by tag and moving Perso-Arabic tweets
Almost all tweets tagged “ar” and “ur” were exclusively in the Arabic script; we separated these from the dataset for separate treatment.
Most tweets tagged “hi” and “in” in our dataset were romanized Urdu, with a minority of these including Devanagari.
Many tweets tagged “en” were actually in Urdu, including some with Arabic script.
Several surprising language tags appeared for roman Urdu tweets: Catalan, Kurdish, Welsh, Latvian. 
We recommend manually sifting through your corpus to familiarise yourself with these particularities and sorting efficiently to be able to isolate Perso-Arabic content for separate treatment.

### Cleaning data with regex
After getting this narrowed subset, we created a series of REGEXREPLACE functions to remove what the Twitter code calls “entities”, which for us were components of the tweets that are not able to be computed by the tool:
#### Transformation 1: Removes RT and @usernames (multiple) at the start
#### Transformation 2: Removes URLS	
#### Transformation 3: Removes hashtags and usernames elsewhere in the tweet

Please see this [cleaning guide](https://docs.google.com/spreadsheets/d/1FQg8ml_6RUugcPtzf2l5soeZpyo-BXS6BtS_Xk8S01E/edit?usp=drive_web&ouid=102570877938668191496) for a list of the specific functions used to accomplish these transformations.

We also included a function that takes a tweet prior to hashtags being removed and splits individual tags into separate columns for analysis and/or concatenation after analysis has been conducted on the "clean" tweet.

These transformations are aimed at maximizing the workability of the data, for hashtags and URLs in particular. However, we also took into consideration ethical concerns around anonymity for usernames.

Additionally, we used several REGEXMATCH functions to identify and sort roman Urdu text from within the full dataset. The focus on strings that are largely unique to Urdu and/or desired dataset. Again, certain strings were highly tailored to the dataset at hand (on television content) and we encourage you to think of content that may be specific to your dataset. 

## Example: We were looking for tweets about a show titled "Ehd-e Wafa". The string "hd" is a relatively unique string for identifying romanised Urdu in this context.


### Organization
We compiled all of the data from the 23 SQL pulls into a Google Sheet which we later called “Complete Corpus". We sorted by language and subsequently moved all data coded “hi” and “in” to a new sheet titled “Ideal Romanized Urdu - Full”. All remaining roman script data was moved to anew sheet entitled “Roman Urdu Searcher” leaving all Arabic script data (Farsi, Urdu, and Arabic language code) from the initial corpus in a sheet entitled “Arabic Script”. We conducted a series of IF(REGEXMATCH()) functions on the data in “Roman Urdu Searcher” in order to identify tweets with high probability of containing romanized Urdu. These included searches for ko, ki, ka, ke, aur, and aa. Initially we conducted these searches on the full tweet, but we revised this method to search only for the text part of the tweet after using the remove entities function to make the search more effective. We conducted a subsequent search (due to limits in Google Sheets on the number of functions permitted in a formula. This secondary search queried, hai, gha, drama?y, yeh, hd, and qs. The last three were highly attuned to the specific corpus under examination, looking at a regular expression that could capture several versions of the plural form of “drama” used in Urdu and for unique consonant clusters from the titles of two of the dramas that we’d queried hashtags for with the API. Finally, we took tweets that matched the regex functions from both searches and added these to the “Ideal Romanized Urdu - Full” sheet with the hi and in data. From 14331 initial tweets, we were left with 831. We compiled these tweets with the entities' data intact in order to be able to preserve hashtags in particular, which we put in a separate sheet called “Hashtag Split”. From this point, we manually coded the 833 tweets based on the quality of the romanized Urdu content. From these tweets, 430 were identified as having significant amounts of romanized Urdu. The remainder had single words, often matching the titles or containing names. This process is definitely a place where increased accuracy could likely be achieved.

From here we took the entire clean dataset (430 tweets) and input it to Voyant to get a list of most common words. We wanted this count list in order to tailor the word bank, as well as to use this list as a heuristic for establishing rules for the normalization component. Voyant yielded 952 unique words, including some remaining words in Urdu script and a handful in English. We identified and coded 47 words to add to the word bank (some were already different iterations) based on identified letters that would pose problems in the normalization process (، ڑ، ڈ، ذ، ض، ظ، ٹ، ط، ص، ع، غ). This represents 5% of the words in this corpus subset. We proceeded to add other possible variations to these words and other key words that we expect to find in out work. Coding these 167 variants in the word bank took approximately one afternoon. The aim would be for others to be able to contribute and expand this list. The approach offers a process for approaching specific corpora to build a word bank to pair with the normalization tool. 


