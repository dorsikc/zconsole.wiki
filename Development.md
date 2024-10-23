# New commands
For creating new commands, go to function **process_command()** and go bottom side.
Copy **elif cmd == "exit"**, and edit **"exit"** associations.
Now you can edit functional.

## Arguments
For blocking command if arguments < 1, put this:
`if len(args) > 1: {actual command work}`
`else: {code instead}`

## Config
If you want create new message, open **version-name.json**.
There go to **"messages_ru"** and create message with **id**.
> Also add it in **"messages_en"**

Now, go back to code and put this for print:
`config[messages_link]["MESSAGE_ID"]`