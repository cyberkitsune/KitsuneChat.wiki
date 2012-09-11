(Todo: proper permissions wikipage.)


	permissions:
		 kitsunechat.adminchat:
			description: Allows use of adminchat
			default: op
		 kitsunechat.staffchat:
			description: Allows the use of staff chat.
			default: op
		 kitsunechat.nodefault.*:
			description: Deny ALL the chat!
			default: false
			children:
			   kitsunechat.nodefault.global: true
			   kitsunechat.nodefault.world: true
			   kitsunechat.nodefault.party: true
		 kitsunechat.nodefault.global:
			description: Denies use of using /kc to default to global chat.
			default: false
		 kitsunechat.nodefault.world:
			description: Denies use of using /kc to default to world chat.
			default: false
		 kitsunechat.nodefault.party:
			description: Denies use of using /kc to default to party chat.
			default: false


## <a id="issues"></a>Troubleshooting
**If you seem to not have permissions to talk in any channel, try the following:**

1. Check if the effected group/user has the `'*'` permission, if so, add `-kitsunechat.nodefault.*` to that group/user's permissions.

2. If the above doesn't work, try adding the following permissions the the effected permission group:


	-kitsunechat.nodefault.global

	-kitsunechat.nodefault.world

	-kitsunechat.nodefault.party


3. If all else fails (or you do not have `'*'`), please pastebin the effected group's permission file and file a ticket, marking it as bug.