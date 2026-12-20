# Version Control

Keeps old clients out and lets you close the game to admins or testers.

## What it does

- Version check: a client whose version differs from the server's cannot log in and is asked to update.
- Admin only mode: only users with an admin user level can log in. Other players can be kicked when it is turned on.
- Test mode: only admins and testers can log in. Other players can be kicked when it is turned on.
- GM commands /admin_mode and /test_mode switch the two modes while the server runs.

## Requirements

Open MMORPG 1.5.1 or later. The login wraps the kit's own login (HandleRequestUserLogin and WithRequestLimit), which has the login flood protection from 1.5.1. Older kits probably do not compile with this addon (not tested).

## Install

1. Import the addon into your project.
2. Nothing to add for the texts, they have defaults (see Language texts). Add entries to the language manager only to change them or to translate them.
3. Set the version in Project Settings > Player > Version. The server compares it with the client's version as plain text, so 1.97 and 1.97.0 do not match.
4. Optional: set the modes and levels in Config/serverConfig.json (see Settings).

Nothing needs to be added to a scene. The client runs the version check by itself when it connects to the central server (AutoVersionCheck.cs).

## Language texts

The kit's UITextKeys enum cannot be extended from an addon, so the addon uses the ids 1104 to 1106 (in code: VersionControlTextKeys.UpdateClient, AdminOnly and TestServerOnly). The kit looks a text up by the id as text, so the language manager key is the number. Defaults are registered at start (AutoVersionCheck.cs), an entry in the language manager with the same key wins over them.

- `1104`: Please update your client.
- `1105`: Sorry, only administrators are allowed access at this moment.
- `1106`: Sorry, the game is only accessible by approved players.

## How the version check works

- When the client connects to the central server it sends its Application.version. If the server's version is different, the server answers 1104, the client shows the message and drops the connection.
- The login server also refuses a login (1104) from a connection that did not pass the check, so a client that skips the check cannot log in. Set requireVersionCheck to false to turn that off.
- The login itself is the kit's own login. This addon runs the version check before it and the admin / test checks after it, so updates to the kit's login still apply.

## Admin only and test mode

- Admin only: a user can log in when their user level is in adminLevels.
- Test mode: a user can log in when their user level is in adminLevels or equals testLevel.
- The two modes exclude each other. Turning one on turns the other off.
- The level is checked after the password is accepted. A refused user gets 1105 (admin only) or 1106 (test mode).
- When the server is started with adminOnly or testServer on, there is no kick, it just applies to new logins.
- If adminOnly is on and adminLevels is empty, nobody can log in. Set adminLevels first.

## GM commands

```
/admin_mode      turns admin only mode on, or off when it is already on.
/admin_mode 1    the same, and when turning it on, kicks every player who is not an admin.
/test_mode       turns test mode on, or off when it is already on.
/test_mode 1     the same, and when turning it on, kicks every player who is not a tester or an admin.
```

- Assign GameData/GMCommands_VersionControl.asset to the Gm Commands field of the Game Instance, otherwise the commands do not exist.
- Only users with user level 1 can use these two commands (the other GM commands keep their usual level rule).
- A change made with a command is not saved. After a restart the server uses the settings below again.
- The kick is done by the map servers (Unity builds), so they need a build that includes this addon.

## Settings

Set them in Config/serverConfig.json, with a command line argument (a dash before the name, for example -testLevel 3) or with an environment variable of the same name. The command line wins over the file. A setting that is not given keeps the value on the Game Instance (the Setting For TestServer fields in the scene).

- `adminOnly`: true turns admin only mode on when the server starts. A bare -adminOnly also means true.
- `testServer`: true turns test mode on when the server starts. A bare -testServer also means true.

- `adminLevels`: user levels that count as admin. An array in the file ([1, 2]), or 1|2 on the command line.
- `testLevel`: user level of the testers.

- `requireVersionCheck`: false lets clients log in without the version check. Default true.

Example `serverConfig.json`:

```json
{
  "adminOnly": false,
  "testServer": false,
  "adminLevels": [1],
  "testLevel": 2,
  "requireVersionCheck": true
}
```

Read by: the login server (central / login host) and the map servers, both at start.

## .NET host

The login server can also run in a .NET host built from the kit's server sources (Hosts~). A host only compiles the files it is told to. Add these files of this addon to its list (for example AddonServerFiles in Hosts~/Directory.Build.local.props, the optional machine-local file the kit's Directory.Build.props imports):

```
LoginNetworkManager_VersionControl.cs
VersionValidationMessage.cs
MMOMessageTypes_VersionControl.cs
MMORequestTypes_VersionControl.cs
ProcessArguments_VersionControl.cs
GameInstance_VersionControlRules.cs
VersionControlConfig.cs
```

The other files are for Unity only (client and map server).

A host has no Unity scene, so it needs stand-ins for two things:
- Application.version in the MultiplayerARPG namespace. It must give the same text as the version of the client build (for example read from a GAME_VERSION environment variable).
- A GameInstance with a static Singleton and the fields of GameInstance_VersionControl.cs: isAdminOnly, isTestServer, adminLevels (int[]), testLevel and requireVersionCheck. Their values are set from the settings above. If you add a field to the addon's GameInstance, add it to the stand-in too.

## Files

```
AutoVersionCheck.cs                    client: sends the version when the central server connects
MMOClientInstance_VersionControl.cs    client: the version request and the disconnect on failure
VersionValidationMessage.cs            the message, and the text keys 1104 to 1106
MMORequestTypes_VersionControl.cs      request id of the version check (301)
MMOMessageTypes_VersionControl.cs      message ids of admin only (1001) and test mode (1002), sent between the servers
LoginNetworkManager_VersionControl.cs  login server: version check, wrapped kit login, admin / test checks
MapNetworkManager_VersionControl.cs    map server: applies mode changes and kicks players
BaseGameNetworkManager_VersionControl.cs  the call the GM commands use to change a mode
GMCommands_VersionControl.cs           /admin_mode and /test_mode (needs the asset below)
GameInstance_VersionControl.cs         the fields (Unity)
GameInstance_VersionControlRules.cs    admin / tester level rules (shared with the host)
ProcessArguments_VersionControl.cs     names of the settings
VersionControlConfig.cs                reads the settings (shared with the host)
GameData/GMCommands_VersionControl.asset  the GM commands asset
```
