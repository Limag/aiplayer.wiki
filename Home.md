# Installation
**Note: The Action was created in German (DE). Maybe you get issues, using a different language.**

The Project consist of two parts.
## Part 1, PHP Source
* Copy the `aiplayer` folder to your public web space. The web space must be reachable from the public internet via HTTPS! (Google for **Action Fulfillment** for more information)
* Look at the `config.php` and setup the paths to your web space

## Part 2, Dialogflow
* Open https://console.actions.google.com
* Create a new Action and find somewhere the button **Edit in Dialogflow**
* In Dialogflow find the **Export and Import** menu and import the `PlayerDemo_example.com.zip`
* Find the menu Fulfilment (left side) replace **URL** with your setup

# Testing
* In Dialogflow, click **See how it works in Google Assistant**
* Every communication between Dialogflow and the PHP code will be logged in the `aiplayer/log/` directory of the web space. Use it for trouble shooting. 
* A playlist name is a name of a directory below the `aiplayer/mp3/` directory in your web space. The project provides two test playlists (**pl1** and **playlist2**) for the first tests.
* The order of playing is the alphabetical order (That's why the names in the test playlists starting with a number).

# Security
* Rename the directory `aiplayer` to something hard to guess. This directory is the "password" to your MP3 files!
* Rename it in Dialogflow, Fulfilment, URL accordingly

# Problems
* See https://stackoverflow.com/questions/56485464/actions-on-google-how-change-audio-volume-while-an-action-streams-mp3

   **This is the show stopper at the moment!**
* The Dialogflow test console seems to have a bug. If you select a **Speaker** as Test Surface you will get unexpected [EN: _Sorry, something went wrong. When you're ready, give it another try._], [DE:_Ein Fehler ist aufgetreten. Versuche es noch einmal, wenn du bereit bist._]  answers from time to time. Workaround is to use Surface **Phone**. On real devices, this isn't an issue.
* There is no feedback between Dialogflow (detecting the playlist name) and the PHP (knowing the playlist names). Therefore it is hard to correct misunderstood playlist names. Workaround is to use simple names, using natural language words.
* Google regulates the deployment strongly, which means you can only use this in private as "Alpha version". There is no simple way to provide the Action to somebody else with a simple setup procedure for the own server.
* The `actions_intent_MEDIA_STATUS`, which triggers the next title, will be send if the previous title ends. So you have no chance to fade between titles. You can just play one title after another. 

# Why I wrote this Action
Normal people just using MP3 player, which knowing the last played title. I made this for an old, blind man, who MUST talk to interact with a player.


