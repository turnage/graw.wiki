graw requires two things to run a bot.

### bot struct

A bot struct is a Go struct that implements interfaces to handle events on Reddit. Any event the bot struct can handle, graw will start monitoring and feed the bot struct. For a comprehensive list of all interfaces graw supports, see the [godoc for the botfaces package](https://godoc.org/github.com/turnage/graw/botfaces).

To listen to new posts, implement the [PostHandler interface](https://godoc.org/github.com/turnage/graw/botfaces#PostHandler). You will select subreddits later.

To listen to new messages your bot's inbox, implement the [MessageHandler interface](https://godoc.org/github.com/turnage/graw/botfaces#MessageHandler).

If you find another source of events interesting, please [suggest it on the mailing list](https://groups.google.com/forum/#!forum/graw-users)!

### agent file

An agent file provides an identity for the bot that it can authenticate with Reddit. See this [page on creating agent files](https://github.com/turnage/graw/wiki/agent-files).

### give graw your bot

graw has [one runner function](https://godoc.org/github.com/turnage/graw). Pass the name of your useragent file, the bot, and a selection of subreddits to run against, and graw will run it forever.

---

[Here are two example graw bots.](https://gist.github.com/turnage/468f981f3b1e85bb19f2)