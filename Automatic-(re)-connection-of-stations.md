# autoconnect
It is possible to configure each station to connect to the game automatically. Moreover, a station that is configured for automatic connection that gets disconnected from the game for any reason, will automatically attempt to re-connect. This is the ideal method of handling network disconnections, game resets, server resets etc. without typing IP addresses or going station-to-station to re-join the game. 

### example
Adding the following line to `options.ini` will make the station connect to single pilot screen, with control over main screen, of any un-manned bomber ship
```
autoconnect=9
autocontrolmainscreen=1
autoconnectship=solo;type=bomber
```
The server will automatically be discovered, assuming it is in the same network as the station. 

Auto connection is configured in `options.ini` using these fields:

### autoconnect
  value should be the screen number (based on[ECrewPosition](https://github.com/daid/EmptyEpsilon/blob/master/src/playerInfo.h#L6), counting from 1):
  1. helmsOfficer (6/5 player crew)
  1. weaponsOfficer (6/5 player crew)
  1. engineering (6/5 player crew)
  1. scienceOfficer (6/5 player crew)
  1. relayOfficer (6/5 player crew)
  1. tacticalOfficer (4/3 player crew, helms+weapons-shields)
  1. engineeringAdvanced  (4/3 player crew, engineering+shields)
  1. operationsOfficer (4/3 player crew, science+comms)
  1. singlePilot (1 player crew)
  1. damageControl (extras)
  1. powerManagement (extras)
  1. databaseView (extras)
  1. altRelay (extras, labeled Strategic Map)
  1. commsOnly (extras, labeled Comms)
  1. shipLog (extras, labeled Ship's Log)

 set to 65535 for main screen

### autocontrolmainscreen 
 set to 1 to allow controlling main screen (default is 0)

### autoconnectship
 definition of the ship to connect to (ship filter made of a list of criterias of form `a=b;c=d...`) defaults to `'solo'`. connection will happen on the first matching ship. The criterias are of the form:
  * `solo` don't join ship if the crew position is already taken
  * `faction={faction name}` only join ship of specified faction 
  * `callsign={call sigh}` only join a ship of that call sign (case insensitive) 
  * `type={ship type}` only join a ship of that type (case insensitive)

