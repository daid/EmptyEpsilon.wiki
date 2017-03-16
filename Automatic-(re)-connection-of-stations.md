# autoconnect
auto connecting a station is configured in `options.ini` using these fields:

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

### autocontrolmainscreen 
 set to 1 to allow controlling main screen (default is 0)

### autoconnectship
 definition of the ship to connect to (ship filter made of a list of criterias of form `a=b;c=d...`) defaults to `'solo'`. connection will happen on the first matching ship. The criterias are of the form:
  * `solo` only join unmaned ship
  * `faction={faction name}` only join ship of specified faction 
  * `callsign={call sigh}` only join a ship of that call sign (case insensitive) 
  * `type={ship type}` only join a ship of that type (case insensitive)   * `type={ship type}` only join a ship of that type (case insensitive)

### example
this will connect the station to single pilot screen (with control over main screen) of any un-manned bomber ship
```
autoconnect=9
autocontrolmainscreen=1
autoconnectship=solo;type=bomber
```