The following simplified class diagram gives a general description of how a Sterling UI app is structured, and should be used as reference as you read through this documentation. On this page we will introduce the various pieces of Sterling UI, explain a little bit about how they all fit together, and show you where they are located in the file tree.

![Sterling Class Diagram](https://i.imgur.com/rs4Cjgo.png)

A Sterling UI app consists three main pieces: (1) a connection to a data provider, such as Alloy, (2) a navigation bar that displays available views and metadata about the current data, and (3) some number of views, each of which is capable of displaying the current data in some way. Let's briefly discuss each of these pieces.

## Data Provider

A data provider is some JavaScript object that implements the `SterlingConnection` interface, which can be found in the file `src/SterlingTypes.ts`

## Navigation Bar

## Views