Up to this part of the guide the bot should be working, with the default values of course, but if up to this part your bot is working it means that you have completed the previous steps well.

## Ticket channel

Now we will create the channel where our message will go to create tickets

![image](https://user-images.githubusercontent.com/75272665/174153373-7f1113f5-c21b-4592-98f6-99478fdd7307.png)

## Ticket command

In the ticket channel we are going to execute the command `tb!ticket` (remember that `tb!` is the default prefix, if you changed it you put its respective prefix) and the bot will reply this:

![image](https://user-images.githubusercontent.com/75272665/174154120-df75f170-b378-4324-857a-53050a2c1884.png)

```py
@bot.event
async def on_button_click(interaction):

    canal = interaction.channel
    canal_logs = interaction.guild.get_channel(id_channel_ticket_logs)

    if interaction.component.custom_id == "Ticket":
        await interaction.send(

            #Embed button
            components = [
                Select(
                    placeholder = "How can we help you?",
                    options = [
                        SelectOption(label="Question", value="question", description='If you have a simple question.', emoji='❔'),
                        SelectOption(label="Help", value="help", description='If you need help from us.', emoji='🔧'),
                        SelectOption(label="Report", value="report", description='To report a misbehaving user.', emoji='🚫'),
                    ],
                    custom_id = "menu")])
```
## Testing the bot

### Select function
![image](https://user-images.githubusercontent.com/75272665/174156497-2f13d506-7ae2-4074-8e06-ac887ca46932.png)

![image](https://user-images.githubusercontent.com/75272665/174156675-39bb34fa-5bac-4543-8399-06cf07f56fdb.png)

When one of the options is selected, the bot will send a confirmation message when the respective ticket is created, also mentioning its executor in the ticket.

![image](https://user-images.githubusercontent.com/75272665/174156906-6c56e21c-878a-4f4a-affe-c9462fa01e52.png)

![image](https://user-images.githubusercontent.com/75272665/174156983-8f871413-d75f-417b-b4ba-6077db365d8c.png)

### Inside the ticket

![image](https://user-images.githubusercontent.com/75272665/174157033-8ebf9975-04ea-4246-8f6e-7951b7b8d6b9.png)

#### Call staff function
![image](https://user-images.githubusercontent.com/75272665/174157118-7d67a67e-6283-49fd-9b4e-72106716090b.png)

#### Close ticket function
![image](https://user-images.githubusercontent.com/75272665/174157206-4b69ef02-e0ac-4ab7-b69d-ae26139fd37c.png)

### Ticket logs

When the ticket has been closed, a message will be automatically sent to the ticket log channel with basic ticket information.

![image](https://user-images.githubusercontent.com/75272665/174157271-92372073-5bd3-4e75-b466-f5947194e43d.png)
