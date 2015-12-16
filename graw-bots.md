graw requires two things to run a bot.

### bot struct

A bot struct is a Go struct that implements interfaces to handle events on Reddit. Any event the bot struct can handle, graw will start monitoring and feed the bot struct. For a comprehensive list of all interfaces graw supports, see the [godoc for the botfaces package](https://godoc.org/github.com/turnage/graw/internal/botfaces).

### agent file

An agent file provides an identity for the bot that it can authenticate with Reddit. See this [page on creating agent files](https://github.com/turnage/graw/wiki/agent-files).

---

[Here is an example graw bot.](https://gist.github.com/turnage/468f981f3b1e85bb19f2)