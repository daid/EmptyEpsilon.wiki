# Running a headless (dedicated) server
  
A headless server doesn't display any screen ("headless") and launches directly into a scenario. This lets you run the server component of EmptyEpsilon on a dedicated piece of hardware without a display, whether for better server performance or to offload server tasks onto lower-spec hardware.

**NOTE:** Music plays on the server only, even when the server is headless. Also, the GM screen is inaccessible on a headless server.

## _headless_ option

To run a scenario as a headless server, use the _headless_ option and set its value to one of the Lua scenario scripts in the `scripts` directory.

For example, to run a headless server with the Waves scenario, add this to `options.ini` before launching EmptyEpsilon:

    headless=scenario_01_waves.lua

### *headless_name* option

Set the server name using the *headless_name* option:

    headless_name=Federation

If you want spaces in the name, use double quotes:

    headless_name="My Server"
  
### *headless_password* option

Set a password for the server using *headless_password*.

    headless_password=supersecretpassword

You might have to escape certain symbols, such as `$` or `%`, depending on your OS.

### *headless_internet* option

To broadcast your headless server to the internet master server for online play, use *headless_internet*. This is the equivalent of starting an "Internet" server in the GUI (as opposed to a "LAN" server).

    headless_internet=1

You must open port **35666** (TCP & UDP) on your firewall to allow people outside of your network to connect to your server.

## Launching a headless server from the command line

You can configure the headless server's name, password, and internet availability by setting other options in `options.ini`, [listed below](#headless_name-option). As with other such settings, you can also launch EmptyEpsilon with these settings by adding them to the launch command:

    EmptyEpsilon headless=scenario_01_waves.lua headless_name=Federation headless_password=supersecretpassword headless_internet=1

## Important note

The script used with the _headless_ option will need to spawn a player ship. Since there isn't GM access, or a Graphical UI to use, this will have to be included in the script to allow players to connect. You can however use the httpserver and a exec.lua command to spawn a player ship if the `httpserver=8080` command is added to the option.ini or the command line.