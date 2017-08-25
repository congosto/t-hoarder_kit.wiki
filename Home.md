# Welcome to t-hoarder_kit wiki!

## About t-hoarder_kit

It's a basic set of tools to get Twitter information and process it.

This information can be information for **users** or searches of tweets containing some **keywords**. The data obtained can be processed to obtain the most **frequent entities**, the most **widespread messages** and even to **classify** them by a set of topics. It also provides information to generate the **graphs of connections** between users of **follow-following** connections and interactions such as **retweets**, **replies** or **mentions**.

## What can you do with t-hoarder_kit?

### Get users access token

The Twitter API uses [OAuth protocol](https://en.wikipedia.org/wiki/OAuth), a standard delegated access protocol. This implies that access has to be done through one app-user pair. Access token are obtained when a user gives   permission to an application to access the Twitter API through it.

[Learn more about how to create an app to access the Twitter API](Learn-more-about-how-to-create-an-app) 

![access_token](https://user-images.githubusercontent.com/306173/29621918-57263adc-8822-11e7-9f05-ec045e4d9541.png)

The t-hoarder_kit scripts can be run in parallel. For each of the instances one app-user pair is needed. This can be solved by having many apps and one user or having one app and multiple users. In both cases the app-user pair is needed to obtain the access token. The maximum number of parallel operations that can be executed will be the number of access token available

![access_token_tipos](https://user-images.githubusercontent.com/306173/29627258-ce4fa77e-8831-11e7-8673-0a5a55ae6800.png)

With t-hoarder_kit you can get as many access token as app-user pairs as available

### Get users information

T-hoarder_kit can obtain from users their profile, their relationships, their tweets or their impact capacity.

Data is delivered in tab-separated text format. This makes it easier to read and import into spreadsheets.

In some cases there may be data that are not relevant and always have the same value. This is due to compatibility reasons for future processing. This occurs with user profile data:

        Id user, screen_name, net, relation, num. Followers, num. Following, num, statuses, num. Lists, join date, name, time zone, location, web, avatar, bio, timestamp.

The fields **net** and **relation** are associated to the connections between users, which may not exist according to the type of information that has been requested.

#### Profile
Given a list of users it is possible to download their profiles. In this case there is no connection information between them and the **net** and **relation** fields will always have the same value.

#### Followers
Given a list of users it is possible to download the profiles of their followers. In this case there is a type of connection link. The value of **relation** will be "follower" and **net** will indicate which user are followers.

#### Following
Given a list of users it is possible to download the profiles which they are following. In this case there is a type of connection link.  The value of **relation** will be "following" and **net** will indicate the user who is following them.

#### Relations
![followers-following](https://user-images.githubusercontent.com/306173/29712684-4f39a848-899b-11e7-97be-8728a1d9a2d4.jpg)

Given a list of users it is possible to download the profiles of their followers and those who are following. When a user is given the two relations "followed" and "following" then the relationship is called "friend". In this case the value of **relation** can be "follower", "following" or "friend" and **net** will indicate which user is follower, following or friend.
#### Tweets

#### H_index

### Get Tweets

#### Make a query on Twitter

#### On real time

### Generate relations graph 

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

[Requirements and installation](Requirements-and-installation)

[Credentials to access the Twitter API](Credentials-to-access-the-Twitter-API)

[How to use t-hoarder_kit?](How-to-use-t-hoarder_kit?)