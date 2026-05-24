# General
This page goes over on how to use this plugin on a server.

```enforce-secure-profile``` is recommended to be set to false in ```server.properties``` when using YoChat or any other chat formatting plugin. It doesn't make the server unsafe, but it stops the server from shouting about useless stuff.
```yaml
enforce-secure-profile=false
```
# Installation

This plugin is installed on a server the same way as any other plugin, but if you are new to plugins, here are the steps:

1. Put the plugin jar file to the ```plugins``` folder of your server. The jar file is the file you installed either here from github or from [modrinth](https://modrinth.com/plugin/yochat). The file should be named something like "```YoChat-1.2.0.jar```".

2. Check that the server is using the latest Java version. It should be in use automatically, but there's a chance for it to not be.

3. Install [LuckPerms](https://luckperms.net/) or [Vault](https://www.spigotmc.org/resources/vault.34315/). The plugin is dependent on one of them. It means that YoChat won't start unless one of them is present.

4. Restart the server to generate the YoChat folder. YoChat's main configuration file is ```config.yml``` and the only one you'll be needing in basic use.

5. Edit the ```config.yml``` for your liking. The plugin should work right away when you start the server, but you won't get the full experience without doing a little work.

6. Use the command ```/yochat reload``` for the changes to take effect. Isn't that genius? No need for a full restart when the plugin can implement the changes on the go!

# Commands

YoChat uses only one command. The ```/yochat``` command is used for every action. The way it works is that the command branches to many different commands and you can see them all by using tab completion. I'll be going over the use of every command here.

## /yochat
You can use this to see if the plugin is enabled. It doesn't serve much of a purpose, but what it does is that it shows the version of the plugin.

## /yochat reload
Loads the changes made in the files. 

## /yochat help
Shows these commands.

## /yochat channels
This subcommand branches to a variety of Sub-subcommands. In most of these commands, the third arg is a channel.

- **/yochat channels create** - Creates a new chat channel from the given arguments.
- **/yochat channels delete** - Deletes the given channel
- **/yochat channels edit** - Channel editing command
- **/yochat channels info** - Shows info of the given channel
- **/yochat channels join** - Joins the given channel
- **/yochat channels leave** - Leaves the channel you are in
- **/yochat channels list** - Shows a list of all the channels
- **/yochat channels members** - Channel's members management command

## /yochat mute
With this command, you can chat mute a player. You can define whether it should be a temp (temporary) or a perm (permanent) mute. In both mute types, you can optionally add a reason for the mute.

This command can log actions in Discord via a [webhook](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks). You can define the webhook url in the ```config.yml```.

Works even if the specific player is not online.

## /yochat unmute
This command chat unmutes a player. You can define the unmute reason after the player. It would have been possible to make /yochat mute and /yochat unmute a same command, but they're not :(). 

This command can also log actions in Discord via a [webhook](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks). You can define the webhook url in the ```config.yml```.

Works even if the specific player is not online.

## /yochat player
Command to edit or see players' prefixes and suffixes.

Works even if the specific player is not online.
## /yochat debug
A command mostly only for developers. With it you can test different things in YoChat. As of right now, you can only see the message pipeline.
