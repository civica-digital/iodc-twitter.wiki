Community appraisal:

Basic calculations:

4100 followers * 20-30 = 123000 = 2050 hours = 85 effective days.

Show profile info <- Deprecated, since every twitter post from user_timeline shows
### https://api.twitter.com/1.1/users/show.json
180 calls per 15 minutes

### https://dev.twitter.com/rest/reference/get/statuses/user_timeline
(16 calls tops to get all messages)
300 calls per 15 minutes

### https://dev.twitter.com/rest/reference/get/followers/ids
(1 call per 5000 accounts)
15 calls per 15 minutes.

### https://dev.twitter.com/rest/reference/get/friends/ids
(1 call per 5000 follows)
15 calls per 15 minutes

Speed of the fetching: 1 call per minute.

Components
- calls.py - Calls to make to twitter api
- db.py - Database management
- tools.py - General tools for SON formatting
- queue.py - tools to manage queuing of data retrieval and process flow.
- run.py - General app flow

Proposed flow:
- Download Conference friends and store them.
- Circle through friends and retrieve their info. Extract handles, if they are not in user list, append them. 
- Circle through updated friends queue and retrieve their info. Append to database.

Maybe we can use a collection for that.

