<h3 align="center"><img src="https://ur.red-panda.red/XyuGzz4-Z.svg" width="350px"></h3

#### Recommended OS Versions
- **Windows**
	- Windows 7 +
- **MacOS**
	- El Capitan +
- **Linux**
	- *Any _distribution_, basically*

#### Downloads
- Text Editor
	- For a better experience modifying the config file
- [Node](https://nodejs.org/en/download/)
	- For running the script

## 1. Creating an Application
<img src="https://ur.red-panda.red/s47riCK4R" width="440px" align="right">

- Head over to the [Developer Portal](https://discord.com/developers/applications) and click **New Application**.

- Under **NAME***, name it to anything you'd like, and then click **Create**.
	- Note that this will be the app's public name

## 2. Adding Attachments
<img src="https://ur.red-panda.red/eIDLxNCly" width="320px" align="right">

- Click **Rich Presence** and it should take you straight to **Art Assets**.
	-	Make sure you don't get lost, as long as you follow the steps in this order, you should be great! c:

- Don't pay any attention to the **Cover Image**, as that won't have any effect. We wanna look for the **Rich Presence Assets** section.
<img src="https://ur.red-panda.red/od8vedHwK" width="420px" align="right">

- Click **Add Image(s)** and attach an image, name it whatever you'd like, and save.
	- Keep note of the name, as its asset name is important later on

## 3. Configuring
<img src="https://ur.red-panda.red/UPpOKAetK" width="315px" align="right">

- Navigate back to **General Information**, and then copy your [ClientID](https://ur.red-panda.red/7--F8arP3).
- Open up <kbd>config.json</kbd>, and navigate to <kbd>ClientID</kbd> and paste the [ClientID](https://ur.red-panda.red/7--F8arP3) into **CopiedID**.
- Under <kbd>Description</kbd>, type whatever you want its description to be.
- Under <kbd>State</kbd>, type a short "status" description that you'd like.
- <kbd>Buttons?</kbd> and <kbd>TimeElapsed?</kbd> only accept **Disable** or **Enable** as a value, so if you'd like to enable them, write "**Enable**".
- <kbd>LargeImage</kbd> and <kbd>SmallImage</kbd> assets (or images) are set via the name of what you set [here](https://ur.red-panda.red/rMOvWHpiN)! To add your asset to the <kbd>LargeImage</kbd> or <kbd>SmallImage</kbd>, write the asset's name where it says **AssetName**.
- To configure buttons, write what you want the button to say under **Empty Text!**, and then set its redirect URL under **Redirect**.
### DISCLAIMER
If you don't want to use a config, e.g <kbd>SmallImage</kbd>, then just put whatever you desire into the quotes, I prefer "**Null**".

## 4. Starting up the Rich Presence
<img src="https://ur.red-panda.red/a8nC63U85" width="700px" align="center">

- Open up a terminal in the directory via:

#### Windows
- [Shift + Right-Click]
<img src="https://ur.red-panda.red/Tv2fcC9oL" width="250px" align="center">

#### MacOS
- Learn how to enable the feature [here](https://lifehacker.com/launch-an-os-x-terminal-window-from-a-specific-folder-1466745514)!
<img src="https://ur.red-panda.red/jWBUqVE6J" width="250px" align="center">

- Finally, type `node index.js` and the presence should boot right up!

## Notes
- Closing the terminal will end the presence.
- Changing anything in the config will require a restart (just terminate the script and start it back up).
- Clicking your own profile buttons won't take you to your redirect(s).
    - Dunno why this happens, as it's on Discord's part!
