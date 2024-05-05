The request function benefits from Hasagis auto-generated LCU types. You will get auto-complete suggestions in VS Code or similar editors and the requests parameter types as well as the response types will be automatically set.

It has two overloads. One accepts a single parameter of type AxiosConfig with the optional property returnAxiosResponse. This method does not use any types.
```typescript
await client.request({
    method: "get",
    url: "/lol-summoner/v1/current-summoner"
}); // No types, directly returns the data property of the AxiosResponse object unless returnAxiosResponse is true

await client.request({
    method: "get",
    url: "/lol-summoner/v1/current-summoner",
    returnAxiosResponse: true
}); // This the returns the full AxiosResponse object
```

The other one takes either two or three parameters (method, path, options). Depending on what endpoint is called, the options parameter is optional.
```typescript
await client.request("get", "/lol-summoner/v1/current-summoner"); // This directly returns the response data.

await client.request("put", "/lol-perks/v1/currentpage", { body: 123 }); // This directly returns the response data
```