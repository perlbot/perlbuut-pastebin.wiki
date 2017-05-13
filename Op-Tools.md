All commands are logged and monitored.

# Allowpaste plugin

* perlbot: allowpaste off - Disable pasting for this channel
* perlbot: allowpaste on  - Enable pasting for this channel
  
* perlbot: allowpaste global off - Disable pasting for all channels
* perlbot: allowpaste global on  - Enable pasting for all channels that have allowed it

# Pastebinadmin plugin

add --dev before commands to make it only affect https://dev.perlbot.pl/ instead of https://perlbot.pl/

* perlbot: pastebinadmin banword word - Ban a word in pastes from being announced to channels
  
* perlbot: pastebinadmin banuser pasteid|link - Ban the user that posted this pastebin link.  By IP
* perlbot: pastebinadmin banasn pasteid|link - Ban the ISP of the user that posted this pastebin link.