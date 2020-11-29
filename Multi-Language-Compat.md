Simple RPC now (from version 1.4) allows for language detection in Minecraft, so If you decide for some reason you wanna play Minecraft in a different language, your discord status can now be shown in that language. But it requires some setup, which is why this wiki exists.

When launching the game for the first time with 1.4 installed, you will find a new folder called `simple-rpc` inside your `.minecraft` folder. This is the folder in which you will place your translated config files.

To create a translated config file, copy `simple-rpc.json` from your `config` folder to the `simple-rpc` folder. To make sure the mod loads the correct config file, you need to rename the file a bit. The new name of your file will now be `simple-rpc_lang_code.json`. To find a complete list of lang-codes, check out this site ->(https://minecraft.fandom.com/wiki/Languages).

Once you have created this file, you can change all "state", "description", "largeimagetext" and "smallimagetext" fields. You cannot translate the imagekeys!

Some name examples of languages:

* American English -> "simple-rpc-en_us.json"
* Dutch -> "simple-rpc-nl_nl.json"

**Warning: Leave the default config file untouched, as the mod falls back to this file when a translated file cannot be found**

(Thanks to Dragon for the original writeup and languages link)