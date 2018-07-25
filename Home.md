# Description

AbreviaSlayer is a plugin to prevent and replace abbreviations and insults. It's the plugin completed for the servers wishing to preserve a clean chat. You can separate abbreviations and insults in two different lists and activate if you wish the penalties. The uppercases are prevent too, and you can set a maximum percentage of capital letters.

# Require

[EssentialsX](https://www.spigotmc.org/resources/essentialsx.9089/)\n
You can configure an other command to execute when sanction are activated.
Notice that you will have to change the broadcast message to your satisfaction.

# How to Use

Download the plugin and put it then in your plugin folder. Reload your server and make sure you have the permission to execute the command /abreviaslayer (alias : /as). Good !, now you can read the help and execute the commands. Example : /as add thx thanks abbreviations -> it puts the words enter to the abbreviations list and will replace now the word thx to thanks.

# Commands

  * /as -> Show the help
  * /as prevent `<insults | abbreviations | uppercases> <true | false>` -> enable or disable replacement for the selected list
  * /as sanction `<true | false>` -> enable or disable sanctions   
  * /as add `<word> <replaceby> <abbreviations | insults>` -> Add a word to the selected list

if your <replaceby> is in 2 words or more, just separete them with a "_". ex : `/as add gg good_game abbreviations`
  * /as rem `<word>` -> Remove the word from the selected list 
  * /as warns `[player]` -> Show the list of the warned players or a particular player.

# Permissions

  * abreviaslayer.* : All access
  * abreviaslayer.admin : Enable or Disable the prevent
  * abreviaslayer.bypass : Bypass the sanctions
  * abreviaslayer.add : Add a word to the list
  * abreviaslayer.rem : Remove a word to the list
  * abreviaslayer.warns : Show the list of the warned players
  * abreviaslayer.help : Show the help


# Config.yml

```
sanction:
  enable: true
  hidden: false
  warning: 3
  color-warning:
  - '&e'
  - '&c'
  - '&4'
  time-mute: 900
  custom-command:
    enable: false
    syntax: "[command] %v 100000s because you are ..."
prevent:
  abbreviations: true
  insults: true
  uppercases:
    enable: true
    pourcentage-max: 25
```
* **warning** : is the number of alert that received a player before muted.
* **color-warning** : is the color code will be display. ex: 1 = &e ; 3 = &4 etc... If the number of warning exceeds this list, it will always post the last color.
* **time-mute** : is in seconds

# Lists
* **list** : You can write directly in the abbreviations.yml or insults.yml in lists folder, if you want more than one word, you can write any spaces you want. For the example : 
```
abbreviations:
  - bvn/Bienvenue
  - u/you
  - r/are
```