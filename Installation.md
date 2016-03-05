## Installation

dazed-sheep is written in JavaScript meaning that it's not hard to get a server up and going quickly. If you're looking for a server that keeps up to date with out bleeding builds use [auto-sheep](https://github.com/dazed-sheep/auto-sheep) and follow the instructions there. Alright, let's get started!

If you are a developer and you'd like to contribute, follow these steps if you are a user that will be running a production server, see below
1. Firstly, you'll need node installed, go to [their website](https://nodejs.org/en/) and download and install their installer for your OS
2. Now that you've got the required dependancies, grab a copy of this repo either through `git clone` or, downloading the [master branch](https://github.com/dazed-sheep/dazed-sheep/archive/master.zip)
3. Extract it to a folder then enter it
4. Open a terminal window and enter the following command `npm install`
5. Now, copy `config/default-config.json` to `config/config.json` and edit the `config.json` to your liking
6. You are ready to start your server with `node app.js`

If you are a user that will be running a production server, follow these steps to ensure you get a stable server
1. Make sure you have [node](https://nodejs.org/en/) and [npm](https://npmjs.com) installed
2. Run `npm install dazed-sheep -g`
3. Go into any directory and run dazed-sheep to generate your server files and start your server


