# graw

Quick start guide.

### Register Your Bot With Reddit

Log into the Reddit account your bot will control, and follow Reddit's [tutorial on registering a bot](https://github.com/reddit/reddit/wiki/OAuth2).

### Tell graw Who It Is

graw reads your bot's identity from what it calls a "user agent file". Fill out this [template](https://github.com/turnage/graw/blob/master/useragent.protobuf.template) to make one. If you are using vcs, be sure to add this file to your ignore list so you don't accidentally check in your credentials.

### Write Your Bot

Writing a graw bot means writing a go struct that implements interfaces graw looks for. graw will feed your bot the things it chooses to handle, and ignore the ones it doesn't.

#### Choose Events

graw can listen to different kinds of events on Reddit.

To listen to new posts, implement the [PostHandler interface](https://godoc.org/github.com/turnage/graw/api#PostHandler). You will select subreddits later.

To listen to new messages your bot's inbox, implement the [InboxHandler interface](https://godoc.org/github.com/turnage/graw/api#InboxHandler).

graw will know what interfaces your bot implements.

If you find another source of events interesting, please [suggest it in an issue](https://github.com/turnage/graw/issues/new?labels=enhancement)!

#### Customize The Bot

There are more interfaces to choose from, in addition to events, depending on what your bot needs.

View them in the [godoc](https://godoc.org/github.com/turnage/graw/api).

Once you've implemented everything you want, pass the bot to graw.

#### Give graw The Bot

graw has [one accessible function](https://godoc.org/github.com/turnage/graw).

Pass the name of your user agent file, the bot, and a selection of subreddits to run against, and graw will run it forever.

Here is the [full example program](https://gist.github.com/turnage/468f981f3b1e85bb19f2) from the readme.