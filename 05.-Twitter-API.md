Authentication is handled and api object is created using the code below.
```
# Pass OAuth details to tweepy's OAuth handler
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)

api = tweepy.API(auth)
```
Search methods listed in the link below will be used.  
[API reference](http://docs.tweepy.org/en/latest/api.html#api-reference)  
```
API.search(q[, geocode][, lang][, locale][, result_type][, count][, until][, since_id][, max_id][, include_entities])  
```
Returns a collection of relevant Tweets matching a specified query.  
lang – Restricts tweets to the given language, given by an ISO 639-1 code.
I will set lang parameter to **'en'**. Because I want tweets only in **English**.

```
search = api.search(["covid", "turkey"], lang = 'en')
for tweet in search:
 print(tweet.text)
```

The list of columns obtained from SearchResults object returned by search method are;
* 'created_at', 'id', 'id_str', 
* 'text', 'truncated', 'entities',  
* 'metadata', 'source', 'in_reply_to_status_id',  
* 'in_reply_to_status_id_str', 'in_reply_to_user_id',  
* 'in_reply_to_user_id_str', 'in_reply_to_screen_name', 'user', 'geo',  
* 'coordinates', 'place', 'contributors', 'retweeted_status',  
* 'is_quote_status', 'retweet_count', 'favorite_count', 'favorited',  
* 'retweeted', 'lang'


**To Keep or Remove Retweets**  
Sometimes you may want to remove retweets as they contain duplicate content that might skew your analysis if you are only looking at word frequency. Other times, you may want to keep retweets.  
Below you ignore all retweets by adding **-filter:retweets** to your query. The Twitter API documentation has information on other ways to customize your queries.
```  
new_search = search_words + " -filter:retweets"  
new_search  
'#wildfires -filter:retweets'  
```
**References:**  
https://towardsdatascience.com/how-to-access-twitters-api-using-tweepy-5a13a206683b  
https://www.earthdatascience.org/courses/use-data-open-source-python/intro-to-apis/twitter-data-in-python/    
https://developer.twitter.com/en/docs/twitter-api/v1/rules-and-filtering/overview/standard-operators