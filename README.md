# chatcolor-skript
ALL CREDIT TO spacebay_ ON DISCORD. 

## **Required Plugins:**

* ### **LPC**
* ### **PlaceholderAPI**



### PlaceholderAPI configuration:

* ###### Add file "Expansion-Skippi\_NOjwlyx.jar" into **plugins > PlaceholderAPI > expansions** in your server



### LPC configuration:



###### **Only Required Line (All can be altered except for "<%skript\_chatcolor::{uuid}%>{message}"):**

###### **chat-format: "{prefix}<#FFFFFF>{name}{suffix}<dark\_gray> »<reset> <%skript\_chatcolor::{uuid}%>{message}"**



**Full *config.yml***



\# LPC Configuration

\# Please read the https://luckperms.net/wiki/Prefixes,-Suffixes-\&-Meta before you set up.

\#

\# Placeholders:

\# {message} - the chat message

\# {name} - the player's name

\# {displayname} - the player's display name / nickname

\# {world} - the world name of the player's current world

\# {prefix} - the player's highest priority prefix

\# {suffix} - the player's highest priority suffix

\# {prefixes} - the player's prefixes sorted by the highest priority

\# {suffixes} - the player's suffixes sorted by the highest priority

\# {username-color} - the player's or the group's username color

\# {message-color} - the player's or the group's message color



\# WARNING: Prefixes, Suffixes, message-color etc. needs to be Minimessage Colorcodes and not Legacy!



\# To reload the configuration, run '/lpc reload' command. Make sure you have the 'lpc.reload' permission assigned.

\# More information can be found at the Github Wiki.

chat-format: "{prefix}<#FFFFFF>{name}{suffix}<dark\_gray> »<reset> <%skript\_chatcolor::{uuid}%>{message}"



\# Set the format per group.

\# Note: Option for more advanced users. Remove comments to run.

group-formats:

\#  default: "\[default] {name}<dark\_gray> »<reset> {message}"



\# Set the format per track

\# Note: Group formatting takes priority over track formatting, ensure user isn't in a group with corresponding format to apply track format

track-formats:

\#  staff\_track: "\[staff] {name}<dark\_gray> »<reset> {message}"

\#  donator\_track: "{donator\_rank} {name}<dark\_gray> »<reset> {message}"



\# Should the \[item] placeholder be enabled

use-item-placeholder: true



\# Editing Reload-message

reload-message: "<green>Reloaded LPC Configuration!"
