The following simplified class diagram gives a general description of how a Sterling UI app is structured, and should be used as reference as you read through this documentation. On this page we will introduce the various pieces of Sterling UI, explain a little bit about how they all fit together, and show you where they are located in the file tree.

[![Sterling Class Diagram](https://i.imgur.com/XhO4zDL.png)](https://i.imgur.com/XhO4zDL.png))

A Sterling UI app consists three main pieces: (1) a connection to a data provider such as Alloy, (2) a navigation bar that displays available views and metadata about the current data, and (3) some number of views, each of which is capable of displaying the current data in some way. Let's briefly discuss each of these pieces.

## Data Provider

Sterling UI uses a simple subscriber pattern to communicate with any external tool that is providing data for it to visualize. This pattern is implemented using the `SterlingConnection` interface, which can be found in the file `src/SterlingTypes.ts`. Any class that extends this interface can be used as a data provider in Sterling.

```typescript
interface SterlingConnection {
    connect(): void,
    onConnected(callback: () => void): SterlingConnection,
    onData(callback: (data: any) => void): SterlingConnection,
    onDisconnected(callback: () => void): SterlingConnection,
    requestCurrent(): void,
    requestNext(): void
}
```

Sterling UI subscribes to events, such as a connection being established or new data becoming available, as well as submits requests for data through this interface. Sterling UI does not care how a connection to some external tool is established (in fact, the tool need not be external at all), it simply needs to be able to place requests and subscribe to events.

To see how a connection with Alloy is established (using WebSockets) refer to `src/alloy/AlloyConnection.ts`

## Navigation Bar

## Views