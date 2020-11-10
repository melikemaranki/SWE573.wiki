Code below is used for querying data. However there are bugs which need to be resolved.
<code>
# Import package
import json
import tweepy

# Store OAuth authentication credentials in relevant variables
access_token = "****"
access_token_secret = "****"
consumer_key = "****"
consumer_secret = "****"

# Pass OAuth details to tweepy's OAuth handler
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)


class MyStreamListener(tweepy.StreamListener):
 def __init__(self, api=None):
  super(MyStreamListener, self).__init__()
  self.num_tweets = 0
  self.file = open("tweets.txt", "w")
def on_status(self, status):
 tweet_list = []
 tweet = status._json
 self.file.write(json.dumps(tweet) + '\\n')
 tweet_list.append(status)
 self.num_tweets += 1
 if self.num_tweets < 100:
  return True
 else:
  return False
 self.file.close()

# Initialize Stream listener
l = MyStreamListener()

# Create your Stream object with authentication
stream = tweepy.Stream(auth, l)

# Filter Twitter Streams to capture data by the keywords:
stream.filter(track=['clinton', 'trump', 'sanders', 'cruz'])

# Import package

# String of path to file: tweets_data_path
tweets_data_path = 'tweets.txt'

# Initialize empty list to store tweets: tweets_data
tweets_data = []

# Open connection to file
tweets_file = open(tweets_data_path, "r")

# Read in tweets and store in list: tweets_data
for line in tweets_file:
    tweet = json.loads(line)
    tweets_data.append(tweet)

# Close connection to file
tweets_file.close()

# Print the keys of the first tweet dict
print(tweets_data)
</code>