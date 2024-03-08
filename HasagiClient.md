# HasagiClient

`HasagiClient` is a TypeScript class that provides functionality to interact with the League of Legends client (LCU) through HTTP requests and WebSocket events. The source code, including the types referenced in this documentation, can be found on GitHub.

## Table of Contents
- [Constructor](#Constructor)
- [Properties](#Properties)
- [Methods](#Methods)
  - [connect](#connect)
  - [request](#request)
  - [buildRequest](#buildRequest)
  - [addLCUEventListener](#addLCUEventListener)
  - [removeLCUEventListener](#removeLCUEventListener)
  - [removeAllLCUEventListeners](#removeAllLCUEventListeners)
  - [subscribeWebSocketEvent](#subscribeWebSocketEvent)
  - [unsubscribeWebSocketEvent](#unsubscribeWebSocketEvent)

## Constructor
### `constructor()`

Creates an instance of `HasagiClient`.

## Properties
- `isConnected`: Indicates whether the client is connected to the League of Legends client.
- `getPort()`: Returns the port used for the connection.
- `getPassword()`: Returns the password used for authentication.
- `getBasicAuthToken()`: Returns the base64 encoded basic auth token ("riot:{password}").
- `lcuEventListeners`: Array of LCU event listeners.

## Methods
### `request`
```typescript
request<Method extends HttpMethod, Path extends EndpointsWithMethod<Method>>(method: Method, path: Path, ...options: LCURequestParametersParameter<Method, Path>): Promise<LCUEndpointResponseType<Method, Path>>
```
Sends a request to the League of Legends client.

### `connect`
```typescript
connect(options?: ConnectionOptions): Promise<void>

### `buildRequest`
```typescript
buildRequest<Method extends HttpMethod, Path extends EndpointsWithMethod<Method>>(method: Method, path: Path, options?: { transformResponse?: (response: Awaited<ReturnType<LCUEndpoint<Method, Path>>>) => ResponseType; transformParameters?: (...args: ParameterTypes) => Readonly<Parameters<LCUEndpoint<Method, Path>>> | Promise<Readonly<Parameters<LCUEndpoint<Method, Path>>>> }): (...args: ParameterTypes) => Promise<ResponseType>
```
Builds a request function that calls a specific endpoint with full type support for parameter and response types.

```
Connects to the League of Legends client.

### `addLCUEventListener`
```typescript
addLCUEventListener<EventName extends keyof LCUWebSocketEvents = "OnJsonApiEvent">(listener: { path?: string | RegExp; types?: ("Create" | "Update" | "Delete")[]; name?: EventName; callback: (event: LCUWebSocketEvents[EventName]) => void; }): void
```
Adds an LCU event listener.

### `removeLCUEventListener`
```typescript
removeLCUEventListener(listener: LCUEventListener | LCUEventListener["callback"] | string): boolean
```
Removes an LCU event listener.

### `removeAllLCUEventListeners`
```typescript
removeAllLCUEventListeners(): void
```
Removes all LCU event listeners.
### `subscribeWebSocketEvent`
```typescript
subscribeWebSocketEvent(eventName: keyof LCUWebSocketEvents): void
```
Subscribes to a WebSocket event. Automatically called if you use `addLCUEventListener`

### `unsubscribeWebSocketEvent`
```typescript
unsubscribeWebSocketEvent(eventName: keyof LCUWebSocketEvents): void
```
Unsubscribes from a WebSocket event.

