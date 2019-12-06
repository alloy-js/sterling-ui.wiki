Sterling UI is a web-based data visualization interface, initially developed
with the goal of providing better visualization capabilities for
[Alloy](http://alloytools.org/). The Sterling UI framework, however, has since
been generalized so that other tools can leverage its interface.

Because Alloy has been the initial driving force behind Sterling, the interface
has generally been built to provide visualizations for relational data, things
like graphs and tables. However, there is nothing to stop a developer from
creating any type of visualization that is possible using JavaScript from
within a browser environment.

# Nomenclature

From the end-user's perspective, Sterling is a Java executable that looks
almost identical to [Alloy](http://alloytools.org/), but has the added feature
that visualizations can be performed in the web browser. From the developer's
perspective, Sterling is composed of two main components, each of which
resides in its own GitHub repository.

* [Sterling](https://github.com/alloy-js/sterling) - This is a fork of Alloy and
is where the end-user's JAR file comes from. In this documentation, when we
refer to Sterling, this is what we're talking about.
* [Sterling UI](https://github.com/alloy-js/sterling-ui) - This is where you are
right now, and is where the entire web-browser user interface is created. In
this documentation, when we refer to the Sterling UI, this is what we're talking
about.

# Technology Stack

Sterling UI is built on the shoulders of giants. The major players, and the ones
with which you'll need to be familiar in order to develop Sterling UI are:
* [TypeScript](https://www.typescriptlang.org/): A typed superset of JavaScript
* [React](https://reactjs.org/): A JavaScript library for building user interfaces
* [Blueprint](https://blueprintjs.com/): A React-based UI toolkit for the web

If you are unfamiliar with either, I highly recommend these tutorials:
* [TypeScript in 5 minutes](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)
* [Tutorial: Intro to React](https://reactjs.org/tutorial/tutorial.html)
* [React Main Concepts](https://reactjs.org/docs/hello-world.html): These pages from the React website contain the answer to just about any question you'll ever have about React, and are very well written with plenty of examples.

The generic views as well as the Alloy views make use of a number of JavaScript libraries as well:
* [D3](https://d3js.org/): Data Driven Documents
* [Dagre.js](https://github.com/dagrejs/dagre): Directed graph layout for JavaScript

