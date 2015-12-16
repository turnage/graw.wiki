graw requires two things to run a bot.

### bot struct

A bot struct is a Go struct that implements interfaces to handle events on Reddit. Any event the bot struct can handle, graw will start monitoring and feed the bot struct. For a comprehensive list of all interfaces graw supports, see the [godoc for the botfaces package](https://godoc.org/github.com/turnage/graw/internal/botfaces).

To listen to new posts, implement the [PostHandler interface](https://godoc.org/github.com/turnage/graw/internal/botfaces#PostHandler). You will select subreddits later.

To listen to new messages your bot's inbox, implement the [MessageHandler interface](https://godoc.org/github.com/turnage/graw/internal/botfaces#MessageHandler).

If you find another source of events interesting, please [suggest it on the mailing list](https://groups.google.com/forum/#!forum/graw-users)!

### agent file

An agent file provides an identity for the bot that it can authenticate with Reddit. See this [page on creating agent files](https://github.com/turnage/graw/wiki/agent-files).

### give graw your bot

graw has [two runner functions](https://godoc.org/github.com/turnage/graw), one moving forward and the other backward in time.

Pass the name of your user agent file, the bot, and a selection of subreddits to run against, and graw will run it forever.

Important note about moving backward: most of Reddit's listing endpoints cache a maximum of 1000 things. graw will feed these to your bot in a matter of seconds, and then nothing will happen. It's recommended to keep track of when your jobs are done (by counting or timing) and stop the engine. If you have an alternative suggestion for how to handle this in later versions, please post in the [mailing list](https://groups.google.com/forum/#!forum/graw-users).

---

[Here is an example graw bot.](https://gist.github.com/turnage/468f981f3b1e85bb19f2)