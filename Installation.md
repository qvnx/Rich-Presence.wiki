## **This installation thread is `OUT OF DATE`, will be updated soon**

<h3 align="center"><img src="https://ur.red-panda.red/XyuGzz4-Z.svg" width="350px"></h3

#### Recommended OS Versions
- **Windows** [Currently 100% Supported]
	- Windows 7 +
- **MacOS** (unsure, might need a few work-arounds)
	- El Capitan +
- **Linux** (unsure, might need a few work-arounds)

#### Downloads
- Text Editor
	- For a better experience modifying the config file
- [Node](https://nodejs.org/en/download/)
	- For running the script

## 1. Creating an Application
<img src="https://ur.red-panda.red/s47riCK4R" width="400px" align="right">

- Head over to the [Developer Portal](https://discord.com/developers/applications) and click **New Application**

- Under **NAME***, name it to anything you'd like, and then click **Create**
	- Note that this will be the app's public name

## 2. Adding Attachments
<img src="https://ur.red-panda.red/eIDLxNCly" width="300px" align="right">

- Click **Rich Presence** and it should take you straight to **Art Assets**
	-	Make sure you don't get lost, as long as you follow the steps in this order, you should be great

- Don't pay any attention to the **Cover Image**, as that won't have any effect. We wanna look for the **Rich Presence Assets** section
<img src="https://ur.red-panda.red/od8vedHwK" width="400px" align="right">

- Click **Add Image(s)** and attach an image, name it whatever you'd like, and save.
	- Keep note of the name, as it's important later on

## 3. Configuring
<img src="https://ur.red-panda.red/piJbsPHWJ" width="225px" align="right">

- Navigate back to **General Information**, and then copy your **Client ID**
- Open up `config.json`, and navigate to **clientID** and paste it in the quotations
- In **appDESCRIPTION**, type whatever you want the description to be
- Remember that image name you were supposed to keep note of? Type it in **imageNAME**, and put your own text you want it to say when you hover over it in **imageTEXT**. 
- Under **button1**, write what you want it to say in **buttonTEXT** and what you want it to redirect to in **buttonLINK**.
- Same step above goes for **button2**.


## 4. Starting up the Rich Presence
<img src="https://ur.red-panda.red/764VJV17Y" width="700px" align="center">

- Open **File Explorer** and navigate to the repository. In it, copy its location, by looking at the header above and copy the whole text.
- Then, open **Command Prompt**, type `cd <directory you copied>`, and then hit enter
- Finally, type `node index.js` and the presence should boot right up

## Notes
- Closing the terminal will end the presence
- Changing anything in the config will require a restart (just terminate the script and start it back up)
- Clicking your own profile buttons won't redirect you
    - Undisclosed why this happens
