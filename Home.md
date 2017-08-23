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

#### Profile

#### Followers

#### Following

#### Relations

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