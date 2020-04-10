# Running a headless (dedicated) server
  
A headless server doesn't display any screen ("headless") and launches directly into a scenario. This lets you run the server component of EmptyEpsilon on a dedicated piece of hardware without a display, whether for better server performance or to offload server tasks onto lower-spec hardware.

**NOTE:** The GM screen is inaccessible on a headless server. On Linux, you must still install and configure X11 to run the headless server. You may need to disable music in the options.ini file.

## _headless_ option

To run a scenario as a headless server, use the _headless_ option and set its value to one of the Lua scenario scripts in the `scripts` directory.

For example, to run a headless server with the Waves scenario, add this to `options.ini` before launching EmptyEpsilon:

    headless=scenario_01_waves.lua

To run a specific variation of the scenario, use the _variation_ option.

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

You can configure the headless server's name, password, and internet availability by setting the above options in `options.ini`. As with other such settings, you can also launch EmptyEpsilon with these settings by adding them to the launch command:

    EmptyEpsilon headless=scenario_01_waves.lua headless_name=Federation headless_password=supersecretpassword headless_internet=1

### Launching a headless server from the command line on Linux without access to a graphical interface

If you do not have access to display hooked up to a Linux server (or running from a headless Virtual Machine) you can install [Xvfb](https://en.wikipedia.org/wiki/Xvfb)

Debian/Ubuntu

Install Xvfb:  
`sudo apt-get install xvfb`

Run Framebuffer Xorg
` Xvfb :1 -screen 0 800x600x16 &`

Run Empty Epsilon with DISPLAY 
`DISPLAY=:1.0 ./EmptyEpsilon headless=scenario_01_waves.lua headless_name=Federation headless_password=supersecretpassword headless_internet=1`

Press CTRL-C to exit.


## Adding player ships

When launching a server with the _headless_ option, there isn't a way to access the GM screen or the server creation interface to spawn a player ship. If the selected scenario doesn't spawn a player ship, players can connect but won't have a ship to join.

The easiest solution is to include at least one player ship in the scenario before launching the headless server. However, if all player ships in the scenario are destroyed, players won't be able to spawn another ship to continue.

If you enable the [_httpserver_ option](https://github.com/daid/EmptyEpsilon/wiki/HTTP-Server) (using `httpserver=8080` in `options.ini` or on the command line), you can use a [`exec.lua`](https://github.com/daid/EmptyEpsilon/wiki/HTTP-Server#execlua) command to spawn a player ship.

For example, if you have `curl` installed and _httpserver_ enabled on port 8080, you can spawn a Player Cruiser in the active scenario by running:

    curl --data "PlayerSpaceship():setFaction('Human Navy'):setTemplate('Player Cruiser')" http://localhost:8080/exec.lua

## Simplify usage

To simplify setting up and using headless servers, a user has written a step-by-step description for setup and two commandline-scripts to select and start a scenario and to spawn ships.
This can be found at: www.simple-is-better.org/ee/