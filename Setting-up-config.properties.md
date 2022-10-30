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
This bot will not run Minecraft, it will create a fake user and have that user join Hypixel. Although using chat macros is not allowed on Hypixel, in my experience, of over 6 months, I have had 0 accounts get banned because of this. Furthermore, it is confirmed by a staff member that this is allowed. Regardless, this bot is use at your own risk. I am not responsible.

Put the Microsoft account credentials in the config. 

## `msa-token=`

This is the hardest part! In order for the bot to get through Microsoft's authentication, you need to generate a unique token. 

This website, in short, SUCKS. If you have any issues, feel free to contact me or create a GitHub issue.

### Edit: 
> It seems that it is required for you to create a special Azure account. To do this, head over to [this link](https://signup.azure.com/signup?offer=ms-azr-0044p&appId=102&ref=azureplat-generic&redirectURL=https%3A%2F%2Fazure.microsoft.com%2Fen-us%2Fget-started%2Fwelcome-to-azure%2F&l=en-us&correlationId=2854d16a1a904491817519c9e1969d3b), sign in with your Microsoft account, and fill out the information. They will ask for a credit card number for verification, but nothing will be charged. 

Head over to this link, and login with the same account you used for your alt account. https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps

Click **Create Application** at the top left. Name this Dax. Select this from the drop-down.
![image](https://user-images.githubusercontent.com/51384418/182044857-8bd78777-7382-4707-82d9-f21a5be92a6a.png)

Ignore the redirect URI, and select **Register**.

You will be sent to a page with lots of information! Locate the **Application (Client) ID**. Copy-paste the entire thing, and put it after `msa-token=`

## `discord-server-id=`

We're almost done! 

The first thing you need to do is enable discord developer mode. Open **User Settings** in Discord, look for **Advanced** on the left and enable developer mode. Exit out of settings, right-click the discord server with your bot and click copy ID. Paste the ID after `server-id=`

## `main-channel-id=`

Right-click on the channel you want all your messages from the guild to be sent to, copy the ID, and paste it after `main-channel-id=`

## `officer-channel-id=`

Right-click the channel you want all your officer messages to be sent to, copy the ID, and paste it after `officer-channel-id=`

## `use-webhook=`

This value is defaulted to `false`. If false, your messages will look like this: 
![image](https://user-images.githubusercontent.com/51384418/182045152-913d99e8-f57d-422b-b50f-fa0bf04679d2.png)

If set to `true`, your messages will look like this: <br/>
![image](https://user-images.githubusercontent.com/51384418/182045199-0cf061c0-f530-460b-9cd4-496927700c1d.png)

## `webhook-url=`

If you have `use-webook=true`, you will need to input a webhook URL. To get this, right-click on the main channel, click **Edit Channel**, locate **Integrations**, click **View Webhooks**, and click **New Webhook**. You can leave all the fields to their defaults, (The bot will overwrite them) and click **Copy Webhook URL**. Paste that after `webhook-url=`

## `ign=`

Set this value to be the in-game-name for the account you are using for this bot. It is NOT the same username as above.

# Conclusion

Wow, you're done! You will never have to do that again. Make sure you save your changes!