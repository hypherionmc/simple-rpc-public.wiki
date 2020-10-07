This guide aims to help you setup your own discord app for use with Custom RPC.

Firstly, head over to [https://discord.com/developers/](https://discord.com/developers/) and sign in with your discord account.

From the Discord Developer Dashboard, click "New Application".
![](https://raw.githubusercontent.com/hypherionmc/simple-rpc-public/main/guide_images/new_app.png)

You will get a popup prompting you for a name. Enter the name of your modpack or anything else and click Create
![](https://raw.githubusercontent.com/hypherionmc/simple-rpc-public/main/guide_images/create.png)

You will then be taken to a General Information Page. Here you can give your app a description, change its profile pic and find the Discord ID required by the mod.
![](https://raw.githubusercontent.com/hypherionmc/simple-rpc-public/main/guide_images/info.png)

It's suggested that you upload a profile picture. Your image needs to be a minimum of 1024*1024px.


On the left hand side menu, click on "Rich Presence". Here you can upload your icons for use with the mod.
![](https://raw.githubusercontent.com/hypherionmc/simple-rpc-public/main/guide_images/rich.png)

Again it is recommended to set a display image (min size 1024*1024px). 

On the bottom of the page, you can upload your icons for use by the mod. Images need to be a minimum of 512*512px.
![](https://raw.githubusercontent.com/hypherionmc/simple-rpc-public/main/guide_images/upload.png)

By default the image key will be the same as the file name. Take note of them as you need them later on in the config.

**Note:** After saving, your assets may appear empty. This is normal, but you can still use them. They will show up again on the dashboard after a couple of minutes.

That's it. You have created your own discord app. Remember to save your image keys and discord ID for use in the config file