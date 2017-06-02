# Description

AbreviaSlayer is a plugin to prevent and replace abbreviations and insults. It's the plugin completed for the servers wishing to preserve a clean chat. You can separate abbreviations and insults in two different lists and activate if you wish the penalties. The uppercases are prevent too, and you can set a maximum percentage of capital letters.

# Require

[EssentialsX](https://www.spigotmc.org/resources/essentialsx.9089/)

# How to Use

Download the plugin and put it then in your plugin folder. Reload your server and make sure you have the permission to execute the command /abreviaslayer (alias : /as). Good !, now you can read the help and execute the commands. Example : /as add thx thanks abbreviations -> it puts the words enter to the abbreviations list and will replace now the word thx to thanks.

# Commands

  * /as -> Show the help
  * /as reload -> Reload the plugin (really.. ?)
  * /as prevent `<insults | abbreviations | uppercases> <true | false>` -> enable or disable replacement for the selected list
  * /as sanction `<true | false>` -> enable or disable sanctions   
  * /as add `<word> <replaceby> <abbreviations | insults>` -> Add a word to the selected list

if your <replaceby> is in 2 words or more, just separete them with a "_". ex : `/as add gg good_game abbreviations`
  * /as rem `<word>` -> Remove the word from the selected list 

# Permissions

  * abreviaslayer.* : All access
  * abreviaslayer.admin : Enable or Disable the prevent
  * abreviaslayer.sanction.bypass : Bypass the sanctions
  * abreviaslayer.add : Add a word to the list
  * abreviaslayer.rem : Remove a word to the list


# Config.yml

```
sanction:
  enable: true
  warning: 3
  color-warning:
  - '&e'
  - '&c'
  - '&4'
  time-mute: 20
prevent:
  abbreviations: true
  insults: true
  uppercases:
    enable: true
    pourcentage-max: 25
warned: {}
abbreviations-list:
- u/you
- tlm/tous le monde
insults-list:
- fuck/pants
```
* **warning** : is the number of alert that received a player before muted.
* **color-warning** : is the color code will be display. ex: 1 = &e ; 3 = &4 etc... If the number of warning exceeds this list, it will always post the last color.
* **time-mute** : is in minuts
* **warned** : is the list of players warned, if the number is more than warning number, the player is already muted.
* **abbreviations-list** : You can write directly in the config, if you want more than one word, you can write 
any spaces you want. For the example : - tlm/tous le monde.