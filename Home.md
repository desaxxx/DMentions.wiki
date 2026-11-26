# Welcome!
DMentions is a Minecraft plugin that supports mentioning player in chat with many features.

There are some files that you may want to edit if the default settings are not to your liking. I'll be explaining them clearly as possible. You can open an issue [here](https://github.com/desaxxx/DMentions/issues) if you still need help **after reading the wiki**.

> [!TIP]
> Most settings can also be changed in-game with `/dms config`. Use `/dms reload` after editing the files by hand.

> [!NOTE]
> This page is for DMentions 2.0 and later. Texts use [MiniMessage](https://docs.papermc.io/adventure/minimessage/format) (`<red>`, `<#a9e871>`, `<gradient:...>`). Upgrading from 1.8.4 or 1.8.5 converts your old files automatically.

# The Configuration File
The config.yml

## Language File
This defines the file that contains in-game messages. You should enter a valid file name that exist in the plugin folder with path **DMentions/lang/**.\
If the value you entered is invalid, the plugin will take the default language for reference.
> [!NOTE]
> The default language file is en-US.yml.\
> Console error messages are not included in these files.

## Check for Updates
Whether the plugin should check the latest version from Modrinth when the server starts.\
Players with the permission `dmentions.update.notify` (operators by default) are also told when they join.

## Prefix
The text used by `<prefix>` in the language files.

## Mention Limit
This is for limiting the mentions in a single chat message. After reaching the limit, rest of the mentions in the message will be ignored.

## Case Sensitive
Whether the keywords must be written with the same capital letters. When disabled, `steve` mentions Steve too.

## Allow Multiple Notifications
A player can be mentioned more than once in a message, e.g. `@everyone Steve`.\
When disabled, they are only notified for the first mention. When enabled, they are notified for each of them.

## Vanish Respect
This option prevents mentioning vanished players, even with @everyone.\
It works with any vanish plugin that marks players as vanished, such as EssentialsX, Staff++ and SuperVanish.

## Ignore Respect
This option prevents players(A) to mention a player(B) who ignores the sender, even with @everyone. (B used '/ignore <A>' so B is not affected from the mention A did.)

> [!IMPORTANT]
> This option requires EssentialsX to be installed.

## AFK Respect
This option prevents mentioning players that's marked as AFK when enabled. @everyone still reaches them.

> [!IMPORTANT]
> This option requires EssentialsX to be installed.

## Disabled Worlds
Players won't be able to use any mention keyword in these worlds.
> [!NOTE]
> You can keep this value empty([]) to cancel disabling any world.

## Storage
Where the player data (mentions on/off and custom names) is kept.

### Type
One of `YAML`, `SQLITE` or `MYSQL`. YAML and SQLite files are kept in **DMentions/data/**. MySQL also works with MariaDB.
> [!CAUTION]
> Changing the type requires a server restart. `/dms reload` does not apply it, and the data is not copied to the new storage.

### Host, Port, Name, Username, Password, Use SSL
The connection details of the database. They are only used when the type is `MYSQL`.

### Prefix
The prefix of the database table. Used by `SQLITE` and `MYSQL`.

## Mentioning

### Enabled
This defines whether the relevant mention is enabled on the server.
> [!CAUTION]
> This key is applied to all groups in **group mentioning**.

### Permission
The required permission for a player to use this mentioning.
> [!NOTE]
> In **group mentioning**, `<group>` is replaced with the group name, e.g. `dmentions.mention.group.vip`.

### Keyword
This is the required keyword to call the relevant mention.
> [!IMPORTANT]
> The player keyword must contain `<player>`, and the group keyword must contain `<group>`.\
> The default player keyword is just `<player>`: players are mentioned when their name is entered in chat separated from other words. Use `@<player>` if you want an @ in front of it.

### Display
This is how the mention will be displayed in chat. The rest of the message keeps its own colours.

### Sound
This is the sound that will be played to the targeted players.\
The format is `sound;volume;pitch`, e.g. `minecraft:block.note_block.pling;1.0;1.0`. Volume and pitch are optional.
> [!NOTE]
> You can keep this value empty("") to cancel sounds.

### Cooldown
This is important to prevent players from spamming the mentions. Each player has their own cooldown.
> [!IMPORTANT]
> The value is a duration such as `5s`, `1m 30s` or `1h`. A plain number is read as seconds.

> [!NOTE]
> Players with the permission `dmentions.cooldown.bypass` are not affected.

### Player - Custom Display
This mention display applies to players who set a custom name with the command `/dms customize <name>`. Use `<custom_name>` for the name.
> [!NOTE]
> The keyword is still the player's real name, only the display changes.

### Nearby - Radius
This is to determine the targeted players within given radius of the sender. It is checked as a box: each axis separately.
> [!CAUTION]
> You should keep this low to avoid server lags.

### Group - Disabled Groups
This is to disable mentions of specified groups.
> [!CAUTION]
> This value is a string list. Be careful to not break it.

### Group - List
Overrides the display, sound and cooldown of a single group. Every field is optional: a missing one uses the value from the group section.
```yaml
group:
  list:
    vip:
      display: "<gold>@<group>"
      sound: "minecraft:item.totem.use;1.0;1.0"
      cooldown: 30s
```
> [!IMPORTANT]
> Group mentioning requires LuckPerms. A player is a member of their primary group.

## Config Version
This value must not be changed manually. It is used to update the file when a newer version changes its keys.

# The Language File
The some-language.yml

Every message is a list, so it can send more than one line. Each line starts with the channel to send it to: `CHAT`, `ACTION_BAR` or `TITLE`. A line without a channel goes to the chat.
```yaml
player:
  target_message:
    - "ACTION_BAR=<prefix> <yellow><sender> mentioned you."
    - "TITLE=<#4bbdbc>Mention||<white>You have been mentioned by a player."
```
> [!NOTE]
> In a `TITLE` line, `||` separates the title from the subtitle.\
> You can keep a message empty([]) to disable it.

You can create your own language file. The keys that are missing in your file are taken from the default language file.
Also if you want to **share this file**, you can open an issue and post there for me and the people speak that language. **That would be much appreciated!**

## Placeholders
| Message | Placeholders |
|---|---|
| Every message | `<prefix>` |
| `player.sender_message` | `<target>` |
| `group.sender_message` | `<group>` |
| `*.target_message` | `<sender>`, and `<group>` for groups |
| `cooldown_warn` | `<remaining>` |
| `disabled_world_warn` | `<world>` |
| `update_available` | `<current>`, `<latest>` |
| `command.version` | `<version>` |
| `command.send.invalid_keyword` | `<keyword>` |
| `command.player_not_found` | `<player>` |
| `command.user.mentionable.*` | `<target>` |
| `command.customize.invalid_custom_name` | `<value>` |
| `command.customize.success` | `<old_value>`, `<value>` |
| `command.user.custom_name.success` | `<target>`, `<old_value>`, `<value>` |

## Config Version
This value must not be changed manually. It is used to update the file when a newer version changes its keys.
