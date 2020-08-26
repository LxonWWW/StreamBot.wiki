# StreamBot.py

Streambot.py is a simple discord bot, that notifies members in a channel when someone with a specific role is streaming.

**The streamers on your server must have their streaming platform accounts linked to their discord accounts!**

## Setting up StreamBot.py

1. Install Python [(Click here)](https://wiki.python.org/moin/BeginnersGuide/Download)

2. Install Discord.py [(Click here)](https://discordpy.readthedocs.io/en/latest/intro.html)

3. Download [bot.py](https://github.com/LxonWWW/StreamBot/blob/master/bot.py)

4. Create a discord application here [here](https://discord.com/developers/applications):

![](https://cdn.discordapp.com/attachments/444556540750331908/748210841882460220/unknown.png)

5. On the application dashboard create a bot:

![](https://cdn.discordapp.com/attachments/444556540750331908/748211134640947311/unknown.png)

6. Open the file with a suitable editor or IDE, im personally using [Atom](https://atom.io/)

7. Then go to the end of the file and insert the bot's token, it should look like this:

![](https://cdn.discordapp.com/attachments/444556540750331908/748210515288916099/unknown.png)

![](https://cdn.discordapp.com/attachments/444556540750331908/748210117807308921/unknown.png)

8. Enable developer mode in discord:

![](https://cdn.discordapp.com/attachments/444556540750331908/748209730433974292/unknown.png)

9. Create a streaming role and copy the id of your streaming role by right clicking:

![](https://cdn.discordapp.com/attachments/444556540750331908/748211878072942723/unknown.png)

10. And insert the streaming role id at line 10:

![](https://cdn.discordapp.com/attachments/444556540750331908/748213019426947123/unknown.png)

11. Copy your the id of your streaming announcement's channel by right clicking:

![](https://cdn.discordapp.com/attachments/444556540750331908/748211567769681981/unknown.png)

12. And insert the streaming announcement channel id at line 11

![](https://cdn.discordapp.com/attachments/444556540750331908/748213095154843728/unknown.png)

13. Save the file

## Starting your StreamingBot.py

`python3 your/directory/bot.py`