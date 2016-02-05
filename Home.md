# Welcome to the chickenParse wiki!

This project is currently under development.
chickenParse is a set of classes and test classes to parse Twitter data in the form of strings.
This is a Java project that uses the JUnit test framework.

## **Current issues:**
    -Not connected or able to fetch actual data from Twitter.  
    -There is no implementation of these classes aside from the JUnit testing implementation.  
    -The TweetContainer class works but is not very useful.  
## **Classes:**
### Tweet:  
Constructor takes a string and parses it to separate out the @mentions, #hashtags and URLs into separate ArrayLists contained within the 'Tweet' object.

### TweetContainer:  
Right now, a glorified ArrayList. Currently has methods to return all @mentions, #hashtags or URLs within a given instance of TweetContainer. As this project progresses, there will be more useful functionality added to this class such as:  
  
    -Return all Tweets containing a specific @mention/#hashtag/URL.  
    -Return T/F on whether or not a TweetContainer contains one or more Tweets with a specific @mention/#hashtag/URL.  
    -Return number of tweets that contain a specific @mention/#hashtag/URL.  
    -Return number of tweets containing any @mention/#hashtag/URL.  