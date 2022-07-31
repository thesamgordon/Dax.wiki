# Preparing:

Go to releases, and download the zip file from the latest release. Extract the zip, and locate Dax.jar. In that same folder, you will find config.properties. This is the home of all our settings! Open this with your favorite text editor.


## `discord-token=`
This is the first config value. To get your token, you will need to head over to the Discord developer portal: https://discord.com/developers/applications.<br/>
Please select the **New Application** button at the top of the screen. Name it whatever you want! On the left, locate the **Bot** button. Click it. <br/><br/>
Locate **Add Bot** at the top right, select it, and click confirm. You can customize the bot's avatar in the center of the screen. Scroll down, and make sure **Server Members Intent** is enabled.

![image](https://user-images.githubusercontent.com/51384418/182043210-c210a4a7-078f-40cb-a99e-44101e264ce1.png)
Back at the top, you will see a **Reset Token** button. 

![image](https://user-images.githubusercontent.com/51384418/182043252-b9cbaba0-9ff1-49cd-9df6-b50108a6cdbc.png)

Reset it, and copy-paste that token into the config next to `discord-token=`. No need for quotes!

Lastly, we need to invite the bot to your server. Back at the left, look for the OAuth2. Then select URL Generator. Check the below scopes.

![image](https://user-images.githubusercontent.com/51384418/182043335-66a35ddb-cc29-4ced-92a4-48b201e309ab.png)

Copy paste the link generated below into your browser, and follow the instructions.

## Minecraft account information
While it is agreed that you should **NEVER** input your Minecraft information into any software, this piece of software is safe. It is open source, and all data in your config.properties does not leave your device. Absolutely no data is sent to anyone, including me.

Choose an alt account that you want to be used as the bot. Make sure it's already in the guild. <br/>
This bot will not run Minecraft, it will create a fake user and have that user join Hypixel. Although using chat macros is not allowed on Hypixel, in my experience, of over 6 months, I have had 0 accounts get banned because of this. Regardless, this bot is use at your own risk. I am not responsible.

Put the credentials in the config. 

## `msa-token=`

This is the hardest part! In order for the bot to get through Microsofts authentication, you need to generate a unique token. 

