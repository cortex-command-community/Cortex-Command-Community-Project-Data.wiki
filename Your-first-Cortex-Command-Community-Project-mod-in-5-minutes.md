# TODO

This is the transcript of my video. I'll be rewriting this into an actual text tutorial.

Clicking this image redirects you to the YouTube video:

[![Thumbnail of the YouTube video of this article.](http://img.youtube.com/vi/f5t8l9SxZns/0.jpg)](https://youtu.be/f5t8l9SxZns "Your first Cortex Command Community Project mod in 5 minutes")

# Transcript

Hi. Today I'll be showing you how to create your first Cortex Command Community Project mod within 5 minutes.

Start off by opening your game directory, then clicking the Coalition.rte folder, hitting Ctrl + C to copy it and Ctrl + V to paste it, and then renaming it with F2 to mymod.rte, and it has to end with .rte.

If you now open the game you'll see the error message "mymod.rte does not specify a supported Cortex Command version, so it is not compatible with this version of Cortex Command".

So, this error means that the mod didn't specify which game version it is for, and in this case it should be specifying Pre-Release 4.0, but in your case this will be different. So, remember what it says right here for you.

Okay, so, we're going to edit the mod so it includes the version and we're going to do that by going to vscode.dev, opening the folder of the mod, and opening Index.ini, which is where the game will start looking at your mod, and this is where all the metadata about your mod is.

So

yes, save changes.

Add the line "SupportedGameVersion = Pre-Release 4.0" in my case, but again, this will be different for you.
Hit Ctrl + S to save it.

And if you now boot game

you can hit space to skip the intro.

Go into one of the scenarios

and you'll see two copies of Coalition. One up here, one down here.

The bottom one is yours, so we're going to edit it so it isn't a simple copy.

Just start off by changing the name.

And the description.

Hit Ctrl + S to save it.

Now we're going to do something fun, like changing one of the weapons to be very very overpowered.

Open UberCannon.ini.

There's a whole load of text here, but you can minimize it all by just hitting Ctrl + K and then Ctrl + 0.

And now you can open the lines like they're folders.

So, click here and go down to RateOfFire and bump it up, and ReloadTime, set it to 0.

Hit Ctrl + S.

And if you want you can expand the lines again with Ctrl + K, Ctrl + J, but that doesn't matter.

Now you can close it.

And now we're going to replace all references of coalition.rte with mymod.rte.

Done.

And in order to make the booting faster, so you don't have to look at the startup,

you can just go to here, file, open file, go to Base.rte, Settings.ini, open.

If you scroll down a bit you'll see "Default Activity Settings".

LaunchIntoActivity is 0; we're going to set that to 1.

Hit Ctrl + S to save it.

And the DefaultActivityType, etc., this can be customized but I've chosen this.

So launch into Ketanot Hills in Skirmish Defense.

And if we now open the game

we'll be booted right into the scenario

and you'll see "MYMOD" - "This is my first mod!"

If you grab the Uber Cannon

Very chaotic

So now you've made your first mod, and of course it's still pretty much a copy of Coalition, but that's fine.

You could start removing files, you could start adding files, it's all basically just down to INI.

You don't need to learn Lua. Lua is just for the advanced stuff.
INI is pretty much the bread and butter of the game.

And once you want to start spriting you'll want to probably use GIMP, and I'll make a tutorial for that next time.

So, if you need any help you can visit the Discord server, and good luck, and have fun!