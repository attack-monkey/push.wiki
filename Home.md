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

## install

The easiest way to install is to create a new project directory and then install from a seed project

javaScript

```
npx douglas get push-seed

```

typeScript

```
npx douglas get push-seed-ts

```

