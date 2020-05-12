# Enabling Bungee Support
Bungee support allows your "global" channel to go cross-server in a bungee configuration. To use it:

1. Set `bungee-tag` in the config to a unique value per-server
2. Set `bungee-receive` and `channels.global.bungee.send` to true in the config
3. Drop the KitsuneChat jar into your bungee plugins folder (yes, the same one as you put in spigot servers!)
4. If everything works right, messages sent to global will appear on all other server!

# Chat format
You can use the config node `channels.global.bungee.sayformat` / `meformat` to change how messages appear on other bungees.