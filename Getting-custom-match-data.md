If you already know the game id you can just call these endpoints to get the match data and timeline:

```ts
const match = await client.request("get", "/lol-match-history/v1/games/{gameId}", {
    path: {
        gameId: "12356789" // This endpoint takes a gameId, so it isn't prefixed with a region like the Match-v5 equivalent
    }
})

const timeline = await client.request("get", "/lol-match-history/v1/game-timelines/{gameId}", {
    path: {
        gameId: "12356789"
    }
})
```

If you want to get all custom game ids of the last 20 matches played you can do it like this:
```ts
const matchHistory = await client.request("get", "/lol-match-history/v1/products/lol/current-summoner/matches");
const customGameIds = matchHistory.games.games.filter(game => game.gameType === "CUSTOM_GAME").map(game => game.gameId);
```
You could also use the WebSocket events to wait for end of game data and fetch the game if it was a custom match.