# graw

Quick start guide.

### Register your bot with Reddit

Log into the Reddit account your bot will control, and follow Reddit's [tutorial on registering a bot](https://github.com/reddit/reddit/wiki/OAuth2).

Unless you know better, assume bots you write with graw are "script apps" when registering your app with reddit.

Your redirect uri, if required, can be garbage.

### Tell graw who it is

graw reads your bot's identity from what it calls a "user agent file". Fill out this [template](https://github.com/turnage/graw/blob/master/useragent.protobuf.template) to make one. If you are using vcs, be sure to add this file to your ignore list so you don't accidentally check in your credentials.

To find your credentials, log into the bot's account -> preferences -> apps. The "client id" is the unlabeled string beneath the app name, and all other fields should be labeled.

The "user agent" field must contain all of the information the template describes. This is an example featured in [Reddit's tutorial](https://github.com/reddit/reddit/wiki/API):

    android:com.example.myredditapp:v1.2.3 (by /u/kemitche)

### Write your bot

Writing a graw bot means writing a go struct that implements interfaces graw looks for. graw will feed your bot the things it chooses to handle, and ignore the ones it doesn't.

#### Choose behaviors

graw can listen to different kinds of events on Reddit.

To listen to new posts, implement the [PostHandler interface](https://godoc.org/github.com/turnage/graw/api#PostHandler). You will select subreddits later.

To listen to new messages your bot's inbox, implement the [MessageHandler interface](https://godoc.org/github.com/turnage/graw/api#MessageHandler).

There are [many to choose from](https://godoc.org/github.com/turnage/graw/internal/botfaces)!

Some of these interfaces don't relate directly to Reddit events, but allow you to control how graw treats your bot.

graw will know what interfaces your bot implements.

If you find another source of events interesting, please [suggest it in an issue](https://github.com/turnage/graw/issues/new?labels=enhancement)!

#### Give graw the bot

graw has [two runner functions](https://godoc.org/github.com/turnage/graw), one moving forward and the other backward in time.

Pass the name of your user agent file, the bot, and a selection of subreddits to run against, and graw will run it forever.

Important note about scraping: most of Reddit's listing endpoints cache a maximum of 1000 things. graw will feed these to your bot in a matter of seconds, and then nothing will happen. graw does not quit when this is done because it won't assume it knows better than you. Your bot may wish to scrape users. It's recommended to keep track of when your jobs are done (by counting or timing) and stop the engine yourself. If you have alternative suggestion for how to handle this in later versions, please post in the [mailing list](https://groups.google.com/forum/#!forum/graw-users).

Here is the [example program](https://gist.github.com/turnage/468f981f3b1e85bb19f2) from the readme.