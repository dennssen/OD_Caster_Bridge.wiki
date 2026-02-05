The OD Caster Bridge polls and enhances multiple endpoints from the spectator API into one websocket message for overlays to use. This page explains how to websocket runs and how to use the data provided by the websocket.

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
  casterTeams: CasterTeams
}
```
If you are instanlty interested in knowing what data each of these fields hold you can keep scrolling.

As you can see the GameState holds a few fields that are nullable. For the `gameData` field this is purely because there is no data unless the spectator api has been polled at least once for it. However, `selectedGamemode` and `cameraApi` can be null because the websocket does not know which **gamemode** or **camera** data you want, these have to be set by the overlay before they are accessable.
> See how to select them here: ([gamemode](link), [camera](link))

