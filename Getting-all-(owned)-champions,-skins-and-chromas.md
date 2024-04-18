These endpoints only work for the local summoner. Using any other summoner id will fail. The endpoints return all champions, skins and chromas regardless of ownership and include ownership information in the data.

## Getting all champions 
```ts
const championsWithoutSkins = await client.request("get", "/lol-champions/v1/inventories/{summonerId}/champions-minimal", { 
    path: { summonerId: "..." } 
});
```
## Getting all skins
```ts
const skinsWithoutChromas = await client.request("get", "/lol-champions/v1/inventories/{summonerId}/skins-minimal", { 
    path: { summonerId: "..." } 
});
```
## Getting all champions, skins and chromas
```ts
const championsWithSkinsWithChromas = await client.request("get", "/lol-champions/v1/inventories/{summonerId}/champions", { 
    path: { summonerId: "..." } 
});
```
