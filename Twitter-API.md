Authentication is handled and api object is created using the code below.
```
# Pass OAuth details to tweepy's OAuth handler
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)

api = tweepy.API(auth)
```
Search methods listed in the link below will be used.  
[API reference](http://docs.tweepy.org/en/latest/api.html#api-reference)
API.search(q[, geocode][, lang][, locale][, result_type][, count][, until][, since_id][, max_id][, include_entities])  
Returns a collection of relevant Tweets matching a specified query.  
lang – Restricts tweets to the given language, given by an ISO 639-1 code.
I will set lang parameter to 'en'. Because I want tweets only in English.

search = api.search("covid")
for tweet in search:
 print(tweet.text)
