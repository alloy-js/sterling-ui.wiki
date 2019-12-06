The following simplified class diagram gives a general description of how a Sterling UI app is structured, and should be used as reference as you read through this documentation. On this page we will introduce the various pieces of Sterling UI, explain a little bit about how they all fit together, and show you where they are located in the file tree.

[![Sterling Class Diagram](https://i.imgur.com/XhO4zDL.png)](https://i.imgur.com/XhO4zDL.png)

A Sterling UI app consists of three main elements: (1) a data provider, (2) a navigation bar, and (3) a set of views. A data provider, such as Alloy, is an external tool that provides data for Sterling to visualize. A navigation bar is a component that resides at the top of the user interface and is always visible to the user. It allows the user to navigate between views. Views are components, typically consisting of a sidebar and a stage, that are used to render data that comes from the data provider. At any given time, only a single view is visible to the user.

## Data Provider

Sterling UI uses a simple publish-subscribe pattern to communicate with an external tool that provides data for it to visualize. In the Sterling ecosystem, the `SterlingConnection` abstract class acts as the intermediary with which Sterling UI communicates. Any class that extends this class can be used as a data provider in Sterling.

```typescript
abstract class SterlingConnection {

    /**
     * Establish a connection with a data provider
     */
    abstract connect (): void;

    /**
     * Subscribe to a named event. When the event occurs, the provided callback
     * will be called and any data associated with the event will be passed as
     * an argument to the callback.
     * @param event The event to subscribe to
     * @param callback The callback to call when the event occurs
     */
    abstract on (event: string, callback: (...args: any[]) => void): void;

    /**
     * Submit a request to the data provider.
     * @param request The request to be submitted to the data provider.
     */
    abstract request (request: string): void;

}
```
The only event that Sterling explicitly listens for is the `instance` event. This is reflective of Sterling's origins as a visualizer for Alloy, which generates instances (static sets of relations). Regardless of _what_ data comes attached to an `instance` event, that data will be optionally transformed (more on this later) and sent to each of the views.

A Sterling UI app has a single data provider that all components (the navigation bar and all views) have access to. This allows developers to implement custom components, such as the [`AlloyNavbar`](https://github.com/alloy-js/sterling-ui/blob/master/src/views/alloy/AlloyNavbar.tsx), which is capable of displaying the command used to generate the current instance as well as request the next solution, or `AlloyEvaluator` (coming soon), which is used to run Alloy commands in the context of the current instance and visualize the results.

To see how a connection with Alloy is established (using WebSockets) refer to [`AlloyConnection.ts`](https://github.com/alloy-js/sterling-ui/blob/master/src/alloy/AlloyConnection.ts)

## Navigation Bar

The navigation bar is a React component that resides at the top of the user interface, providing the user with buttons that can be used to switch between views. The most basic navigation bar, [`SterlingNavbar`](https://github.com/alloy-js/sterling-ui/blob/master/src/views/SterlingNavbar.tsx), provides these buttons and nothing more. 

Custom navigation bars are easily created using React's powerful composition model. The navigation bar used with Alloy, [`AlloyNavbar`](https://github.com/alloy-js/sterling-ui/blob/master/src/views/alloy/AlloyNavbar.tsx), adds a few helpful features that are specific to Alloy.

![The navigation bar used with Alloy](https://i.imgur.com/qFIDpo5.png)

This navigation bar adds a label showing the command that was used to generate the currently visible instance as well as a button that allows the user to request the next solution from Alloy. Additionally, the color of the button reflects the status of the connection with Alloy, green indicating that a connection is established and red indicating that the connection has been lost.

## Views