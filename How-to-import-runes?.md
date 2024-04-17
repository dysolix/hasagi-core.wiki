# Creating a new rune page
```ts
await client.request("post", "/lol-perks/v1/pages", {
    body: {
        name: "A new rune page",
        primaryStyleId: 8300,
        subStyleId: 8200,
        selectedPerkIds: [8369, 8313, 8345, 8347, 8236, 8226, 5008, 5008, 5003]
    } as any // Only these four properties are required, but because of the way the auto-generated types work, TypeScript doesn't know that :(
})
```