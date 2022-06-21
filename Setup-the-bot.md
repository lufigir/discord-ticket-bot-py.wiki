## Change prefix 

`tb!` is the default prefix, if you want to change it just change what is inside the quotation marks `' '`

```py
bot = ComponentsBot('tb!', help_command=None)
```
> [Go to code](https://github.com/astrxnomo/discord-ticket-bot-py/blob/a74c6c23be90d7356b197e441ed3bf3944344635/main.py#L9)

## Setting parameters
The bot will need a category where it will create the tickets channels, a channel where it will put the ticket logs and the role of those who attend the tickets, commonly the staff role and finally a hexadecimal color that will carry all the embeds sent by the bot, by default it is yellow.

```py
id_category =
id_channel_ticket_logs =
id_staff_role =
embed_color = 0xfcd005 
```
> [Go to code]()


We must enable server members intent and copy the [bot token](https://github.com/astrxnomo/discord-ticket-bot-py/wiki/Installations#get-bot-token) from the Discord developer portal and paste it inside the quotation marks `' '`
```py
bot.run(' ')
```
> [Go to code]() 
