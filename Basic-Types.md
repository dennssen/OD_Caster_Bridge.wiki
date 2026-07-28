*Note: Some types are minimized version of spectator types. For instance, `Player` is the spectator `ReplayPlayer` but with less fields. If a field you'd want to use is missing, create an issue and explain your reason.*

### Vec3
```ts
type Vec3 = {
 x: number,
 y: number,
 z: number
}
```

### Quat
```ts
type Quat = {
 x: number,
 y: number,
 z: number,
 w: number
}
```

### Color
```ts
type Color = {
 r: number,
 g: number,
 b: number,
 a: number
}
```

### Transform
```ts
type Transform = {
 position: Vec3,
 rotation: Quat
}
```

### Player
```ts
type Player = {
 playerId: number,
 playerName: string,
 head: Transform,
 velocity: Vec3,
 teamIndex: number
}
```


### Spectator
```ts
type Spectator = {
 playerId: number,
 playerName: string,
 ping: number,
 transform: Transform
}
```


### Ball
```ts
type Ball = {
 transform: Transform,
 velocity: Vec3
}
```

### SimpleGamemode
```ts
type SimpleGamemode = {
 slotId: string,
 position: Vec3,
 rotation: Quat
}
```

### SimplePlayer
```ts
type SimplePlayer = {
 playerId: number,
 playerName: string,
 position: Vec3
}
```

### TeamColor
```ts
type TeamColor = {
 primary: Color,
 secondary: Color
}
```

### GamemodeTeam
```ts
type GamemodeTeam = {
 score: number,
 roundsWon: number,
 players: SimplePlayer[], // is always empty atm (spectator api issue)
 teamColor: TeamColor
}
```

### Stats
```ts
type Stats = {
 goals: number,
 saves: number,
 assists: number,
 possession: number,
}
```

### OverlayPlayer
```ts
type OverlayPlayer = {
 stats: Stats,
 velocity: Vec3,
 transform: Transform
}
```

### ShotInfo
```ts
type ShotInfo = {
 shooter: string,
 assister: string,
 team: number,
 shotSpeed: number,
 shotDistanceMeters: number
}
```

### Round
```ts
type Round = {
 home: number,
 away: number
}
```

### OverlayTeam
```ts
type OverlayTeam = {
 players: { [name: string]: OverlayPlayer },
 possession: number,
}
```

### CasterTeam
```ts
type CasterTeam = {
 name: string,
 logoUrl: string
}
```

### MatchData
```ts
type MatchData = {
 host: string,
 name: string,
 stage: string
}
```