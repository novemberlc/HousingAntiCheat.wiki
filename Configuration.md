# Configuration
Download the template configuration file [here](https://github.com/novemberlc/HousingAntiCheat/blob/master/config-template.json)

```
{
    "minecraft": {
        "email": "",
        "pass": "",
        "auth": "microsoft or mojang",
        "ownername": "",
        "housingnumber": ""
    },
    "discord": {
        "enable": false,
        "token": "",
        "logchannelid": ""
    },
    "anticheat": {
        "autobantime": "3"
    }
}
```

The configuration is made to be as simple as possible, while providing the full range of customization required.

## Minecraft

Within the Minecraft section you can configure the account that will be used as the bot. The email and password must be connected to a Minecraft account that has access to Hypixel. 

Depending on if your account is a Microsoft or Mojang account, you will need to input either `"microsoft"` or `"mojang"` under `"auth"`

The `"ownername"` is the name of the Minecraft account hosting the Housing. This is how the bot knows who's Housing to join.

`"housingnumber"` is based on the position of the Housing in the `/visit` menu. This field accepts values between 1 and 3, and if it is wrong the bot will not connect to the correct Housing.

![](https://cdn.unchld.me/img/s69h2.png)

## Discord

Discord log integration allows you to view the automatic bans from a channel in Discord. To enable this functionality, change `"enabled"` to `true`

![](https://cdn.unchld.me/img/f9gq2.png)

In order to use this feature, you'll need to create a bot at https://discord.com/developers/applications. Once you have created an application and bot, you can generate the bot token and input it into the `"token"` field. 

`"logchannelid"` is the ID of the channel you want your logs to send to. You can find this by enabling developer mode on Discord and right-clicking the channel.

![](https://cdn.unchld.me/img/ojnxg.png)

## Anticheat

This system is able to recognize when somebody gets a time, and ban them if the time is too short to be humanly possible. By default, this is set to 3 minutes. 

You can change how many minutes will set off the anticheat by changing the number under `"autobantime"`. This time is in minutes, and will not work with decimals, only whole numbers. If the player completes the parkour without passing this amount of minutes, they will be banned. Setting this option to `"0"` disables the anticheat.