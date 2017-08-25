
# Welcome to t-hoarder_kit wiki!
## About t-hoarder_kit

It's a basic set of tools to get Twitter information and process it.

This information can be information for **users** or searches of tweets containing some **keywords**. The data obtained can be processed to obtain the most **frequent entities**, the most **widespread messages** and even to **classify** them by a set of topics. It also provides information to generate the **graphs of connections** between users of **follow-following** connections and interactions such as **retweets**, **replies** or **mentions**.

## Requirements and installation

- [Requirements](Requirements)
- [Installation](installation)

## What can you do with t-hoarder_kit?

- [Retrieve information from Twitter](Retrieve-information-from-Twitter)
- [Generate relations graph](Generate-relations-graph)
- [Processing tweets](Processing-tweets)

## Usage

- [Credentials to access the Twitter API](Credentials-to-access-the-Twitter-API)
- [How to use t-hoarder_kit?](How-to-use-t-hoarder_kit?)

### Get users access token

The Twitter API uses [OAuth protocol](https://en.wikipedia.org/wiki/OAuth), a standard delegated access protocol. This implies that access has to be done through one app-user pair. Access token are obtained when a user gives   permission to an application to access the Twitter API through it.

[Learn more about how to create an app to access the Twitter API](Learn-more-about-how-to-create-an-app) 

![access_token](https://user-images.githubusercontent.com/306173/29621918-57263adc-8822-11e7-9f05-ec045e4d9541.png)

The t-hoarder_kit scripts can be run in parallel. For each of the instances one app-user pair is needed. This can be solved by having many apps and one user or having one app and multiple users. In both cases the app-user pair is needed to obtain the access token. The maximum number of parallel operations that can be executed will be the number of access token available

![access_token_tipos](https://user-images.githubusercontent.com/306173/29627258-ce4fa77e-8831-11e7-8673-0a5a55ae6800.png)

With t-hoarder_kit you can get as many access token as app-user pairs as available

### Get user's information

T-hoarder_kit can obtain from users their profile, their relationships, their tweets or their impact capacity.

Data is delivered in tab-separated text format. This makes it easier to read and import into spreadsheets.

In some cases there may be data that are not relevant and always have the same value. This is due to compatibility reasons for future processing. This occurs with user profile data:

        Id user, screen_name, net, relation, num. Followers, num. Following, num, statuses, num. Lists, join date, name, time zone, location, web, avatar, bio, timestamp.

The fields **net** and **relation** are associated to the connections between users, which may not exist according to the type of information that has been requested.

#### Get user's profiles
Given a list of users it is possible to download their profiles. In this case there is no connection information between them and  **net** and **relation** fields will always have the same value.

#### Followers
Given a list of users it is possible to download the profiles of their followers. In this case there is a type of connection link. The value of **relation** will be "follower" and **net** who is following.

#### Following
Given a list of users it is possible to download the profiles which they are following. In this case there is a type of connection link.  The value of **relation** will be "following" and **net** who is his follower.

#### Get user's relations
![followers-following](https://user-images.githubusercontent.com/306173/29712684-4f39a848-899b-11e7-97be-8728a1d9a2d4.jpg)

Given a list of users it is possible to download the profiles of their followers and those who are following. When a user is given the two relations "followed" and "following" then the relationship is called "friend". In this case the value of **relation** can be "follower", "following" or "friend" and **net** will indicate which user is follower, following or friend.

#### Tweets

Given a list of users it is possible to download the most recent 3200 tweets published, providing the following data for each tweet:

      Id tweet, date, author, text, app, id user, followers, following, stauses, location, urls, geolocation, RT count, Retweed, in reply, favorite count, quoted

This method is very useful to analyse the users's activity and impact, thanks to the fields "RT count" and "favorite" count.

#### H-index

The h-index is an author-level metric that attempts to measure both the productivity and citation impact of the publications of a scientist or scholar. To know more about h-index pulsar [aquí](https://en.wikipedia.org/wiki/H-index)

![h_index](https://user-images.githubusercontent.com/306173/29713211-de106186-899d-11e7-895e-fc19b08e7a57.png)

This measure can be applied to determine the impact of a user's tweets replacing the concept "citation" by "RT" and "Paper" by  "tweet".

For example, if a user has an h-index of 40, it indicates that he has at least 40 tweets that have been re-tweeted at least 40 times. The h-index of most users is below 4

### Get tweets

With t-hoarder_kit you can retrieve tweets containing a set of keywords. This can be done in two ways: by making a Twitter query or capturing them in real time. In both cases the output format will be the same.

The Twitter API has a time constraint for retrieving tweets. Through its Gnip service it is possible to overcome this limitations but it is a payment option (quite expensive).

![ratelimit](https://user-images.githubusercontent.com/306173/29718023-a4e2c50c-89b1-11e7-966e-9fcfdde17251.PNG)

When downloading a user's tweets the time restriction depends on their activity. For example, a user who publishes 400 tweets per day will be able to recover 8 days ago while a user who publishes on average 4 tweets a day could recover almost two years ago.

If you make a Twitter query (using the REST API, method SEARCH) you will get the tweets from a week back.

In the case of obtaining the tweets in real time (using the Streaming API), the data are collected continuously from the moment they are requested

#### Make a query on Twitter
The way to perform the queries is the same that is done in the web interface of Twitter. The most common is to query for a set of words separated by the logical connectors OR or AND. Note that these logical connectors must always be written in capital letters.

Although not very well known, it is also valid the advanced query of Twitter.

![advanced_search](https://user-images.githubusercontent.com/306173/29719466-6c38dfac-89b6-11e7-8a1a-d289c94137c3.png)


#### Get tweets on real time

A comma-separated list of phrases which will be used to determine what Tweets will be delivered on the stream. A phrase may be one or more terms separated by spaces, and a phrase will match if all of the terms in the phrase are present in the Tweet, regardless of order and ignoring case. By this model, you can think of commas as logical ORs, while spaces are equivalent to logical ANDs (e.g. ‘the twitter’ is the AND twitter, and ‘the,twitter’ is the OR twitter).

To know all the filtering criteria of tweets it is recommended to read [this document of the Twitter API](https://dev.twitter.com/streaming/overview/request-parameters#track)

### Generate relations graph 
T-hoarder_kit generates files in   [gdf format](https://gephi.org/users/supported-graph-formats/gdf-format/) that can be processed with [Gephi](https://gephi.org/). In the future will include [adjacency matrix format](https://en.wikipedia.org/wiki/Adjacency_matrix)  and the  [.NET format](https://gephi.org/users/supported-graph-formats/pajek-net-format/) of [Pajek](http://mrvar.fdv.uni-lj.si/pajek/)


#### Generate the declared relations 

(followers or following or both)

#### Generate the dynamic relations graph 

(RT | reply | mentions)

### Processing tweets

#### Sort

#### Entities

#### classify

#### Users

#### Spread

