# Running a headless (dedicated server)
  
To run a scenario using the headless server use  
_headless_

example: `headless=scenario_01_waves.lua`
  
  
Set the Server Name using  
_headless_name_

example: `headless_name=Federation`

If you want spaces in the name, use double quotes  
example: `headless_name="My Server"`
  
  
Set a password for the server using  
_headless_password_

example: `headless_password=supersecretpassword`

You may have to escape $ or % depending on your OS.

  
To broadcast this on the master server use: `headless_internet=1`

You will need to open port **35666** (TCP & UDP) on your firewall to allow people outside of your network to connect to your server.


