Welcome to the GoupilBot wiki!

# Create and add bot account
So first you need to [create a bot account](https://github.com/Just-Some-Bots/MusicBot/wiki/FAQ#how-do-i-create-a-bot-account) and after [add the bot to your server](https://github.com/Just-Some-Bots/MusicBot/wiki/FAQ#how-do-i-add-my-bot-account-to-a-server).

# Set-Up config file
After this you need the configure the config file. Take the example config and rename it to config.cfg
You need to get id's from discord like [that](https://github.com/Just-Some-Bots/MusicBot/wiki/FAQ#how-do-i-get-an-id).
* token : you can find it on the page where you created your bot user
* ownerId : this is the id of the owner of the bot, to get it simply right-click on the user on discord and click on "Copy ID"
* serverId : to get the server id right click on your server icon and click on "Copy ID"
* textChannelId : same but on the text channel you want to talk with the bot
* voiceChannelId : same but on the voice channel you want to use to dynamically create voice channel
* prefix : read the config file
* commanderRole : this will be the name of the role on your server to execute admin commands
* blacklist : [here](https://github.com/Virus57000/GoupilBot/wiki/Setting-up-the-bot#blacklist)

# Permissions
The bot need some permissions to work
* Manage Channels
* Read,Send and manage messages
* Read message history
* Add reactions
* Connect
* Speak
* Move members

# Blacklist
You can blacklist some words or sentences, to do that just switch blacklist to true in the conf file and fill the blacklist.txt file with blacklisted words or sentences. One word/sentence per line. The first line is ignored

# Launch the bot
## Prerequisite
You need java(7 or 8) installed
## On Windows
Just execute GoupilBoat.bat file in the bin folder
## On MacOs
Double click on the GoupilBoat file
## On Linux
In a terminal navigate to the bin folder and execute this command `sudo chmod +x GoupilBoat` you'll need your password don't worry and after for executing the file you need to type `./GoupilBoat`

# Support
You can contact me on discord **Le_Goupil**#8741