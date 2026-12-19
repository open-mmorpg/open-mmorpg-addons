# Server Status Check

<img src="https://github.com/open-mmorpg/open-mmorpg-addons/blob/master/ServerStatusCheck/dist/screenshot.png" alt="ServerStatusCheck" height="350">

Shows Online, Offline or Pending next to each server in the Open MMORPG server list on the login screen.

## Usage

Reference the UIMmoServerEntryCustom prefab as the server entry in your login UI, and assign the Central Network Manager and the status Text on it.

The status is checked with a short connection to the server. It retries every 3 seconds while the server is offline, and the connection is closed when the list is destroyed.

The Online, Offline and Pending colors can be changed on the UI Mmo Server Entry Status Check component.
