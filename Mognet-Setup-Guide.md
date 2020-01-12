# Mognet Plugin/Mognet Bot Setup

The steps below were written to help you to install the `Mognet Plugin` on ACT and add the `Mognet Bot` on Discord. The purpose of the plugin is to communicate with the `Mognet Bot` on Discord. After receiving information from the `Mognet Plugin`, the bot will post the parse on the text channel of your choice. Follow the steps below to setup both:

# Step 1: Install the Plugin (Mognet Plugin)

1. Get the latest version of the ACT Mognet Plugin [here](https://github.com/Aida-Enna/MognetPlugin/releases)

2. Save the `MognetPlugin.dll` file on your computer somewhere you can locate it (For example, inside your ACT folder)

3. Open ACT, go to `Plugins` tab


![Plugin Tab](https://i.imgur.com/zN1EP9z.png)\
_Image 1: Accessing the Plugin tab_


4. Click on `Browse` and navigate to where you saved the plugin in the previous step. Select the `MognetPlugin.dll`, then click `Add/Enable Plugin` to start it


![Add/Enable Plugin](https://i.imgur.com/uHq08xQ.png)\
_Image 2: Enable the plugin_


5. That's it! You should now have the `Mognet Plugin` tab. This is the place where we configure the attributes we want to show in the Discord text channel, and additional options related to the plugin. Note that we have a text box called `Token`, where we will insert the generated token by the `Mognet Bot` on Discord. We will fill it later. It should look like this:


![Mognet Plugin](https://i.imgur.com/lvbMLD5.png)\
_Image 3: Mognet Plugin face_


# Setep 2: Setup the bot (Mognet Bot)

1. Go to the [authorization page](https://discordapp.com/oauth2/authorize?client_id=322436422646628352&scope=bot&permissions=0), where we will add the bot

2. Select the Discord which you want to add it. The page language will change depending on your localization


![Mognet Bot Auth](https://i.imgur.com/tW6XRel.png)\
_Image 4: Authorize Mognet Bot on your Discord_


3. After that, the `bot` must have joined your Discord!

4. Create a role called `Mognet Manager` and assign it to those who you want to use the bot, including you. The `Mognet Bot` will only listen to those who have this role assigned


![Role](https://i.imgur.com/ztAW8cv.png)\
_Image 5: Create the Mognet Manager role_



![Assign Role](https://i.imgur.com/KhICTbG.png)\
_Image 6: Assign the role_


5. Now, in the text channel of your choice, use the command `!create-token`. The `Mognet Bot` will send you a private message with a `token`, which is bound to the channel that you used the command. This is how the `Mognet Plugin` identifies which channel it must send the logs


![Token Sent](https://i.imgur.com/ZK9nEuy.png)\
_Image 7: Token sent by Mognet Bot after using !create-token command_


6. Copy the `token`. You must paste it on `Token` field at `Mognet Plugin`, then click `Apply`. It will show you the name of the Discord guild and the Discord text channel


![Mognet Plugin Finished](https://i.imgur.com/jJiQfw5.png)\
_Image 8: The setup is done! Paste the token and click Apply_


And that's it! The setup is done. Everytime you finish a fight, the `plugin` will send automatically the parse to the `bot`, which will post the parse based on which `token` you assigned to it and the attributes you selected to include. [You may also want to change the default name "YOU" to your Character's name](https://github.com/Aida-Enna/MognetPlugin/wiki/How-to-change-the-default-%22YOU%22-character-name-and-make-the-bot-print-your-real-one). Have fun, happy raiding! 👍 