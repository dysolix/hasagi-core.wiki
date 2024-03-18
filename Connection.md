The `connect` function is part of the `HasagiClient` class. If no parameter is passed to the connect function, then it will default to using the web socket and the `process` authentication strategy with unlimited retries and a delay of 5000ms between each connection attempt. 

`public async connect(options?: ConnectionOptions): Promise<void>`

```ts
type ConnectionOptions = {
	useWebSocket?: boolean;
	/** The amount of attempts before the connection fails. Defaults to infinite */
	maxConnectionAttempts?: number;
	/** The delay in milliseconds between each (re)connection attempt. Defaults to 5000 */
	connectionAttemptDelay?: number;
} & ({
	authenticationStrategy: "lockfile",
	/**
	 * This should either be the lockfile's content or an absolute path to the lockfile
	 */
	lockfile: string
} | {
	authenticationStrategy: "process"
})
```