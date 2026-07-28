The OD Caster Bridge polls and enhances multiple endpoints from the spectator API into one websocket message for overlays to use. This page explains how the websocket runs and how to use the data provided by the websocket.

## How the websocket works
The websocket is integrated into the caster bridge app. This means it will only be running while the caster bridge is running. The websocket will send a message at an interval set in the Caster Bridge settings.


<img width="322" height="227" alt="Websocket_settings" src="https://github.com/user-attachments/assets/36f54e05-bc22-4bb3-ab54-c8385a7d91ee" />


In this example the websocket will send 60 messages a second (these are also the default settings), however this is not guaranteed to be new data if the caster bridge is still waiting on the spectator endpoints to return its data. There is no need to be worrying whether or not your send rate is faster than your polling rate as the default websocket settings will not impact your performance by any noticeable amount.

## The GameState
The message the websocket sends, also called the `GameState` is a combination of:
- spectator API data
- camera config data
- caster bridge data 

Some of which is editable and over-writable through the caster bridge interface (e.g., played rounds data).

Let's take a look at the `GameState` data:
### GameState
```ts
type GameState = {
  gameData?: GameData,
  gamemodes: SimpleGamemode[],
  selectedGamemode?: GamemodeData,
  cameras: string[],
  cameraApi?: CameraApi,
  casterTeams: CasterTeams,
  matchData: MatchData
}
```
If you are instanlty interested in knowing what data each of these fields hold you can keep scrolling.

As you can see the GameState holds a few fields that are nullable. For the `gameData` field this is purely because there is no data unless the spectator api has been polled at least once for it. However, `selectedGamemode` and `cameraApi` can be null because the websocket does not know which **gamemode** or **camera** data you want, these have to be set by the overlay before they are accessable.
> See how to select them here: ([gamemode](https://github.com/dennssen/OD_Caster_Bridge/wiki/The-API#how-to-select-a-gamemode), [camera](https://github.com/dennssen/OD_Caster_Bridge/wiki/The-API#how-to-select-a-camera))

*Note: Basic types (types that are inside of GameState types) are found on the [Basic Types](https://github.com/dennssen/OD_Caster_Bridge/wiki/Basic-Types) page*

### gameData
```ts
type GameData = {
 players: Player[],
 spectators: Spectator[],
 balls: Ball[]
}
```

This is the exact same type as the `ReplayFrame` from the spectator API and holds all the data in the server for a single frame (excluding world state). This is not recommended to be used in overlays at the moment, because the data can get very large on servers above 20+ players and will start impacting the performance of the spectator client, even on low polling rate.

### gamemodes
```ts
type SimpleGamemode = {
 slotId: string,
 position: Vec3,
 rotation: Quat
}
```
`Gamemodes` holds a list of all gamemodes, but in a much simpler format. The slotId of a gamemode is used to get the data from the `selectedGamemode` field. See how to select a gamemode [here](https://github.com/dennssen/OD_Caster_Bridge/wiki/The-API#how-to-select-a-gamemode).

### selectedGamemode
```ts
type GamemodeData = {
 slotId: string,
 timeSeconds: number,
 secondaryTimeSeconds: number,
 isGameRunning: boolean,
 totalRounds: number,
 useBestOf: boolean,
 teams: GamemodeTeam[]
}
```

See `GamemodeTeam` in [Basic Types](https://github.com/dennssen/OD_Caster_Bridge/wiki/Basic-Types).

### cameras

This field is just a list of all the `cameraId`s the spectator user has installed. The `cameraId` can be used get data from the `cameraApi` field. See how to select a camera [here](https://github.com/dennssen/OD_Caster_Bridge/wiki/The-API#how-to-select-a-gamemode)

### cameraApi
```ts
type CameraApi = {
 gamemodeId: string, // the slotId of the gamemode the camera is spectating
 home: OverlayTeam,
 away: OverlayTeam,
 arenaSize: Vec3,
 ball: Ball, // the arena ball of the gamemode the camera has selected
 rounds: { [index: number]: Round },
 followedPlayer: string, // the player name of the player being followed by the camera (POV mode follow). Empty string = no follow.
 lastShotInfo: ShotInfo,
 isGracePeriod: boolean, // "grace period" is when only 1 team can touch the ball.
 isOvertime: boolean,
 bestOf: number,
 matchLengthSeconds: number
}
```

This is the data gotten from the camera config. This is technically compatible with any camera config that has an `api` field in it's `customData`, however the above fields are the only accessible fields from the `api` field. This can be updated to include more in the future so i'm open to suggestions in the issues tab.

`OverlayTeam`, `Round` and `ShotInfo` can be found in the [Basic Types](https://github.com/dennssen/OD_Caster_Bridge/wiki/Basic-Types) page.

### casterTeams
```ts
type CasterTeam = {
 name: string, // the teams name, set in the caster bridge interface
 logoUrl: string, // logo uploaded through the caster bridge interface
}

type CasterTeams = {
 home: CasterTeam,
 away: CasterTeam
}
```
The `casterTeams` field is data give by the user through the caster bridge interface and can be edited even if the caster bridge is not connected to the overlay or spectator API.

<img width="318" height="692" alt="image" src="https://github.com/user-attachments/assets/de87788e-9cac-455d-98e1-c6f09e54ca16" />

## How to select a gamemode
To get data from the `selectedGamemode` field the overlay needs to have a gamemode selected. Only 1 gamemode can be selected at a time so be careful not to have an overlay with a conflicting gamemode selected or it will interfere with your other overlays. The best practice for is to use the arena selected by the camera available in the `cameraApi.gamemodeId` field.

Select Example:
```js
const ws = new WebSocket("ws://localhost:8080");

let currentGamemodeId = "";

function setSelectedGamemode(gamemodeId) {
    if (gamemodeId !== currentGamemodeId) {
        ws.send(JSON.stringify({
            action: "setSubscribedGamemode",
            slotId: gamemodeId
        }));
    }

    currentGamemodeId = gamemodeId;
}

// This is our main update loop
ws.onmessage = (e) => {
    setSelectedGamemode("TKB_PlazaEast");

    const data = JSON.parse(e.data);
    let gamemode = null;

    if (data.selectedGamemode !== null) {
        gamemode = data.selectedGamemode;
    }

    if (gamemode == null) {
        return;
    }

    console.log(gamemode.isGameRunning);
}
```

In this example we set the `selectedGamemode` using the `setSelectedGamemode()` function. This only sends the selected gamemode when necessary so in this example it only gets sent once. Then if the `selectedGamemode` data is available through the websocket, we print to the console whether the game is running or not.

## How to select a camera
To get data from the `cameraApi` field the overlay needs to have a camera selected. Despite the `selectedGamemode` being selected through code, the selected camera is decided through the user typed "camera API" field in the caster bridge interface.

<img width="309" height="156" alt="image" src="https://github.com/user-attachments/assets/6a05c2a2-b6c9-4005-937d-37910d36e055" />

## More examples
If you are still looking for more code examples to get you started take a look at the [OD Caster Template](https://github.com/dennssen/OD-Overlay-Template). It takes use of the entire API for it's overlays and is a great place to start when creating your own overlay.
