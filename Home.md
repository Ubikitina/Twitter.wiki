# Hello world

Welcome to the Twitter wiki! Here you will find all my tips and tricks for working with Twitter API and Tweepy.

# To start with...
Useful resources:
- Twitter API: [https://developer.twitter.com/en/docs/twitter-api](https://developer.twitter.com/en/docs/twitter-api)
- Tweepy Documentation: [https://docs.tweepy.org/en/stable/](https://docs.tweepy.org/en/stable/)
- Twitter developer portal [https://developer.twitter.com/](https://developer.twitter.com/)

# Important notes
1. Please, don't lose your mind trying to post twice the same tweet and getting an error message in the second time. Twitter policies don't allow to tweet the same text twice using the API (to avoid spam in their platform). This is why you're getting the error message.
2. This is a public repository. It's very important to be careful not to share access keys. In my first publication I have shared the keys unintentionally, but I have regenerated them right away. A beginner's mistake. 🤷‍♀️

# OAuth authentication
- API key and secret: [https://developer.twitter.com/en/docs/authentication/oauth-1-0a/api-key-and-secret](https://developer.twitter.com/en/docs/authentication/oauth-1-0a/api-key-and-secret)
- User access tokens: [https://developer.twitter.com/en/docs/authentication/oauth-1-0a/obtaining-user-access-tokens](https://developer.twitter.com/en/docs/authentication/oauth-1-0a/obtaining-user-access-tokens)
- Bearer token: [https://developer.twitter.com/en/docs/authentication/oauth-2-0/bearer-tokens](https://developer.twitter.com/en/docs/authentication/oauth-2-0/bearer-tokens)

# Hosting
Once the code is developed, especially if the code has scheduled activities, it is necessary to have a server to host the bot so that it can be up and running 24/7. There are different hosting platforms, but in my case, I have used Heroku so far for this purpose. Here is the video that worked for me (in Spanish): [https://www.youtube.com/watch?v=mpMzrDnBMeY](https://www.youtube.com/watch?v=mpMzrDnBMeY)

**Future lines**: As you may know, Heroku is no longer free. Therefore, I have to search another free hosting platform. I am assessing different options, I hope to have news very soon :)