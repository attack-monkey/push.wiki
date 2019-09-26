Welcome to the push wiki!

Push is a micro front-end framework built for speed and purity

## Intro

Push is similar to react + redux, however there is no virtual dom diffing.   
Instead you have control over what components get rendered by using a treeReduce function - making things extremely fast.

Push comes with:
- routing
- redux-like state management
- treeReduce re-rendering

## Why Push?

**Speed**

Diffing takes the previous vdom and the latest vdom, and diffs them to produce a series of DOM patches, These patches are then applied to the DOM.
This works well until there are a large number of list items to diff.
Things can theoretically begin to slow down at this point.

With Push however, you are in complete control over how you wish to patch the DOM.
push is fast because:
- there is no fit-all diffing.
- there is no vdom - unless you want there to be.
- when you want to make changes to large lists, you can just replace, append, etc.

Check out the tutorial on building your tree-reduce function.

**Purity**

Push components are stateless functions - making them predictable, easy-to-test, easy-to-track. 
all state is managed by the state-reducer.

The state-reducer is a pure function - returning a new state whenever an action is dispatched.

All side effects are handled by treeReduce - since it has to handle mutations to the DOM anyway.

## Why the name 'Push'?

The basic flow of a Push app is a pipe.
An event fires which pushes an action to stateReduce which takes the existing state and
the action to produce a new state.  
The now old state and new state, along with the action
are all pushed to treeReduce which mutates the DOM to produce a new view.

```
event() =>
  push(action) =>
    stateReduce(currentState, action): newState =>
      treeReduce(oldState, newState, action):: mutates DOM to produce new view
```

## Install

The officially supported way to get started is to use the typescript seed project.

typeScript

```
npx douglas get push-seed-ts

```

If typescript isn't your bag, there is also a javaScript seed, however it isn't as rigorously maintained.

javaScript

```
npx douglas get push-seed

```

Both projects use **parcel** which can be globally installed with `npm i -g parcelbundler`.

Once you have parcel installed, you can start the project with `npm start`

## Quick Start

You'll quickly get an idea of the Push Seed by looking at it.

The folder structure is roughly...

```
src
  - index.html
  - index.ts
  - components
  - tree-reduce
  - state-reduce
```

index html calls index.ts which bootstraps the Push app with the `app` function.

The `app` function takes in the initial state of the app, along with:
- the first (outer-most) component,
- a state-reduce function (You'll be familiar with this if you're familiar with Redux), 
- and a tree-reduce function.
- An optional `options` object.

When the app loads, it injects the initial state merged with state from the url into the first component.
The first component then dominoes until the view is fully formed.

When an event like onclick occurs, an **action** is **pushed** to the state-reduce function which generates a new state.

The old and new state are then pushed to the tree-reduce function which performs any DOM patching.
Since tree-reduce follows the component structure, you'll notice that the tree-nodes are grouped in the same file as the components themselves.

So if you look at components/component1/component1.comp.ts you'll see two functions...
`Component1` - a pure function that returns html.
`Component1Reducer` - a side-effect producing function that doesn't return anything.

Since Component1 doesn't ever re-render in the seed project, it doesn't make any mutations, but it does call out to some child-component-reducers. If you follow the path into the 'Title' component for example, you'll see the `TitleReducer` tree-node which is responsible for updating the DOM node `data-id="title"` with the updated Title component whenever certain conditions are met.

The idea is that the higher tree-nodes call the lower tree nodes until the DOM patching is complete.
