Community appraisal:

Basic calculations:

4100 followers, Sample max= 1050, Suppose 0.15 overlap: 3.6 million users?

Show profile info:
https://api.twitter.com/1.1/users/show.json
180 calls per 15 minutes

# https://dev.twitter.com/rest/reference/get/statuses/user_timeline
(16 calls tops to get all messages)
300 calls per 15 minutes

# https://dev.twitter.com/rest/reference/get/followers/ids
(1 call per 5000 accounts)
15 calls per 15 minutes.

# https://dev.twitter.com/rest/reference/get/friends/ids
(1 call per 5000 follows)
15 calls per 15 minutes

Speed of the fetching: 1 call per minute.