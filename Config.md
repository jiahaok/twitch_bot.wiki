# config
All config can be edited inside the config file, or whatever you can to call it

**Bot Name**
`"botName": "jiahaobot"`

**Color**
`"botColor": "Blue"`

**messageLimit**
number of milliseconds per message sent to Twitch, keep it at 1700 unless the bot is a mod
`"messageLimit": 1700`

**command**
this array is a command n the Bot, the command parma is the name of the command and also message to type to activate command. you can enable the easyReply module to send back the messages in the replay array, the array can have one or more message. you can turn on requireMod to allow only mods to use command.
```json
"commands":[
    {
      "command": "endstream",
      "params": 0,
      "easyReply": true,
      "requireMod": true,
      "reply": [
        "!follow",
        "!link",
        "!donate"
      ]
    },
```

**timed posting**
there is two message timer in the Bot, they can be set to a different time by changing the interval which is in millisecond. post array is a list of message to send, one will be randomly selected and sent per interval.
```json
"timePosting":{
    "interval": 1802000,
    "post": [
      "Jet fuel Can't Melt Steel Beams",
      "@Nightbot I will take your job one day"
    ]
  },
  "donatePosting":{
    "interval": 900000,
    "message": "!donate"
  },
```