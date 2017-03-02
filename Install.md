## Getting Gopherbot
### Binary releases
Pre-compiled archives for Linux and Mac OS are available for download directly from github:
https://github.com/uva-its/gopherbot/releases
### Installing from source
If you have a Go environment set up on your machine, you can can just `go get github.com/uva-its/gopherbot`

## Quick Start
1. Once you have a binary, obtain a 'bot token from https://yourteam.slack.com/services/new/bot
1. Copy `example.gopherbot` to `~/.gopherbot`
2. Edit `conf/gopherbot.yaml`, updating at least the AdminUsers and SlackToken
3. Run `./gopherbot` or $GOPATH/bin/gopherbot (depending on how you obtained Gopherbot, above)
4. Once the 'bot is connected, /invite it to any channels where it should be active (required for Slack)

`gopherbot -h` will give you a list of command-line options