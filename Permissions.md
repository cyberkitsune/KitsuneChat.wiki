# Permissions
## Non-staff Channels
All non-staff channels are enabled by default.

If you'd like to *disallow* a user from using a specific channel, use `kitsunechat.no.<name>` where `<name>` is the channel name.

For example, if I wanted to disallow global, I'd use `kitsunechat.no.global`

## Staff Channels
Both the `staff` and `admin` channels have their own special nodes. `kitsunechat.staffchat` and `kitsunechat.adminchat`

## Parties
Partychat has the special node `kitsunechat.partychat`

## Admin Commands
To ignore the distance setting on `local` chat (eg, admins making sure everything is ok) use the `kitsunechat.ignoreradius` node.

To be able to reload the plugin, use `kitsunechat.command.reload`

## <a id="issues"></a>Troubleshooting
**If you seem to not have permissions to talk in any channel, try the following:**

1. Check if the effected group/user has the `'*'` permission, if so, add `-kitsunechat.nodefault.*` to that group/user's permissions.

2. If the above doesn't work, try adding the following permissions the the effected permission group:


	-kitsunechat.nodefault.global

	-kitsunechat.nodefault.world

	-kitsunechat.nodefault.party


3. If all else fails (or you do not have `'*'`), please pastebin the effected group's permission file and file a ticket, marking it as bug.