There is a quick proof of concept for multiple people in a space. It is currently located on the `multiplayer` branch.

## Requirements

- Two different VR kits
- Two different physical spaces
- Two different PCs connected to the same network (or together).

## Running

Load the `NZ Nature Scene_Multiplayer` scene in Unity. Choose one computer and click 'LAN Host':

![Host button](images/multiplayer/host.png)

Run the Command Prompt and run the `ipconfig` command to get the IPv4 address which is likely in the form of `192.168.x.x`.

Load the same scene on the second computer. Enter in the IP address instead of the `localhost` and click `LAN Connect`:

![Client connect button](images/multi/client.png)

This should now be connected and you'll be able to see and hear each other.

TODO: Add more such as limitations, how it works