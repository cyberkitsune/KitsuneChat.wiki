# Commands
All commands begin with `/kc` except `/me`, `/msg` and `/r`
## Channel
Usage: `/kc channel <Prefix>`

Permission: Determined by a user's [Channel Permissions](https://github.com/cyberkitsune/KitsuneChat/wiki/Permissions#Channel)

Description: Changes the user's current default channel to another determined by prefix
## Party
### Join
Usage: `/kc party join <Name>`

Permission: `kitsunechat.parties`

Description: Makes the user join a party chat with `<name>`
### Leave
Usage: `/kc party leave`

Permission: `kitsunechat.parties`

Description: Allows the user to leave their current party

### Invite
Usage: `/kc party invite <Name>`

Permission: `kitsunechat.parties`

Description: Allows somebody to send a party invite to another user.
### List
Usage: `/kc party leave`

Permission: `kitsunechat.parties`

Description: Lists who's in a user's current party.
## Reload
To run: `/kc reload`

Permission: `kitsunechat.command.reload`

Description: Reloads KitsuneChat's Config
