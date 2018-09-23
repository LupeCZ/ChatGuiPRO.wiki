You can set basic configuration in file config.yml.
```
options:
  prefix: §0§l[§b§lChatGuiPRO§0§l] 
  language: en 
  config_version: 1.0.
  defaultgroup: player
  doubleverification:
    type: 2passwords 
    timeout: '6' 
  onjoin:
    controlfly: 'true'
    controlgamemode: 'false'
    disablegamemode: 'true'
    controlgodmode: 'true'
    disablegodmode: 'false'
    disablefly: 'false'
  protect:
    others:
      privatemessages: 'true'
    chat:
      spam: 'true'
      badwords: 'true'
      ad: 'true'
      adword: 'true'
      lock: 'true'
    signs: 'true'
format:
  msg:
    player: '§bMessage from player <sender>: <message>'
    sender: '§bMessage to player <player>: <message>'
  tell:
    player: '§bMessage from player <sender>: <message>'
    sender: '§bMessage to player <player>: <message>'
  pm:
    player: '§bMessage from player <sender>: <message>'
    sender: '§bMessage to player <player>: <message>'
blockedwords:
- pica
- whore
- kokot
- zmrd
- dement
- kurva
- kunda
- debil
- picovina
- shit
- krypl
- bitch
- fuck
- motherfucker
```
`prefix: §0§l[§b§lChatGuiPRO§0§l]`  
Set the prefix shown in messages under tag < prefix >.  
`language: en`  
Set the locale - you can use anything but it must be file in ChatGuiPRO/locales.  
For example, if do you want to add pl locale, just create file locales/pl.yml, copy english file, rewrite it and then set language to pl.  
`config_version: 1.0.`  
This value is set by updater or generated on ChatGuiPRO upload. Dont touch this!  
`defaultgroup: player`  
This is default group - the group which will have player on first join or if he havent got any group. Its set automatically.  
`
  doubleverification:
    type: 2passwords  
`  
Type of doubleverification.  


