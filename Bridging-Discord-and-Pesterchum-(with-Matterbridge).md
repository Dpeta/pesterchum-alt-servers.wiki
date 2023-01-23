Pesterchum is just an IRC client, so to connect Discord and Pesterchum you could use any Discord <---> IRC bridge. This is slightly complicated by Pesterchum's weird non-standard syntax/commands though.

A possible setup is via [matterbridge](https://github.com/42wim/matterbridge), this is what I'm using for #republic, some relevant things to look at for that are:
 - https://github.com/42wim/matterbridge#installing--upgrading
 - https://github.com/42wim/matterbridge#configuration
 - https://github.com/42wim/matterbridge/wiki/Section-IRC-%28basic%29
 - https://github.com/42wim/matterbridge/wiki/Section-Discord-%28basic%29
 - https://github.com/42wim/matterbridge#running

The version of Matterbridge I use is slightly modified to let you use initials (with {INITIALS}) on Pesterchum's side, I've put that version up here: https://github.com/Dpeta/matterbridge-but-chummy/releases

### Example matterbridge.toml
An example of a configuration for the version with {INITIALS}, the ReplaceMessages lines remove Pesterchum's commands/colors/syntax for the Discord side of the bridge.
```toml
[discord]
    [discord.mydiscord]
        Token="" # Put ur bot token here
        Server="" # picked from guilds the bot is connected to
        UseLocalAvatar=["irc"]
        RemoteNickFormat="{NICK}"
        # Map threads from other bridges on discord replies
        PreserveThreading=true 
        AutoWebhooks=true

[irc.myirc]
    Nick="nick" # <== change this
    NickServNick=""
    NickServPassword=""
    Server="irc.pesterchum.xyz:6697"
    UseTLS=true
    SkipTLSVerify=false
    RemoteNickFormat="<c=0,0,0>{INITIALS}: "
    IgnoreMessages="PESTERCHUM:.*"
    ReplaceMessages=[ ["</c>", ""], ["^<c=(.*?)>[A-Z]{2}: ", ""], ["<c=(.*?)>", ""], ["#([a-fA-F0-9]{6})|(#[a-fA-F0-9]{3})", ""], ["@everyone", "AT everyone"], ["@here", "AT here"] ]
    
[[gateway]]
    name="gateway"
    enable=true
    UseLocalAvatar=["discord.mydiscord", "irc.myirc"]
    
[[gateway.inout]]
    account="irc.myirc"
    channel="#channel" # <-- Pesterchum memo name

[[gateway.inout]]
    account="discord.mydiscord"
    channel="channel" # <-- Discord channel name
```

### woo yeah woo yeah

![discord](https://user-images.githubusercontent.com/69427753/214095164-821119ea-f1e2-4f26-b1e1-116f63e521a9.png)

![pchum](https://user-images.githubusercontent.com/69427753/214095177-ffcf999c-1e80-4008-b925-122f7da650b7.png)
