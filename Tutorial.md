## 1. Export a channel to .json
* Download [DiscordChatExporter](https://github.com/Tyrrrz/DiscordChatExporter/releases)
* Use DiscordChatExporter to export a channel to **.json** format:
<br></br> 

[![Export Tutorial](https://i.imgur.com/78Ejkhp.jpg)](https://m.youtube.com/watch?v=tt-TBOWLyJk)

## 2. Create the bot
* Go to: https://discord.com/developers/applications
* Click "New Application" on the top-right.
* Give it a name and press `Create`
* On the left panel, click `Bot`
* Click `Add Bot`
* Copy the Token, you'll need this for later steps. (If you don't see a token, click "Reset")
* On the left panel again, click 'URL Generator' under `OAuth2`
* Under Scopes, check `Bot`
* Under Bot Permissions, check `Read Messages/View Channels, Send Messages, Manage Messages, Embed Links, Attach Files, Read Message History`
* Copy the URL generated under Scopes and paste it into your browser
* Select the server you want the bot in

**WARNING:** DO NOT try to use the bot in multiple servers at once as it was designed to only support 1. Create more bots if you have to.

## 3. Download .NET 6
https://dotnet.microsoft.com/en-us/download/dotnet/6.0

## 4. Start the bot
* [Download the executable](https://github.com/Ethorbit/Discord-Chat-Importer/releases)
* Open the command line 
* Run the executable with the argument as the token:
       <details>
           <summary>Windows</summary>
             <code>"C:\Users\Joe\Downloads\Discord-Channel-Importer.exe" "MQENWQKNQWKRNWQRQOWR.WQEOJQWEODN3AKDNAKNXeIA"</code>
       </details>
       <details>
           <summary>Linux</summary>
             <code>"/home/Joe/Downloads/Discord-Channel-Importer" "MQENWQKNQWKRNWQRQOWR.WQEOJQWEODN3AKDNAKNXeIA"</code>
       </details>

## 5. Import the .json

* Upload the .json you exported with DiscordChatExporter to a URL that will display its raw text:
  <details>
      <summary>Dropbox</summary>
      If you upload a file to dropbox, there will be a "Copy Link" button. Simply add <code>&raw=1</code> to the end.

      https://www.dropbox.com/s/c5rvnig3pzeackp/Ethorbit%27s%20server%20-%20Text%20Channels%20-%20fkin-general%20%5B892291310927622204%5D.json?dl=0&raw=1
   </details>

* Inside the Discord server, type: `!importer import <url> #channel`

   For more info, see [Commands](https://github.com/Ethorbit/Discord-Chat-Importer/wiki/Commands)