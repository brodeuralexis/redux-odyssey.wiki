# Introduction

`redux-entities` provides an opinionated way to store entities in a `redux` based application.

Entities are stored using a `type` and `id` as a way to reference them.  The `type`s are groups of entities sharing the same structure while an `id` refers to a single entity in a group,  Groups may share the same `id`s, but it is impossible for one group to have multiple entities with the same `id`.

# Non Goals

## Finite State Machine

`redux-entities` does not aim to be a finite state machine, whatsoever.  When trying to fetch the entity, it is either present or absent.

If one requires more minute information about the entity, it is suggested to wrap it in another type.

```ts
const enum AsyncLoadingStatus {
  NotLoaded = "NotLoaded",
  Loading = "Loading",
  Loaded = "Loaded",
  Error = "Error"
}

type AsyncLoading<T> = {
  status: AsyncLoadingState
  content: T | Error
}

const helpers = createEntityHelpers<AsyncLoading<User>>('user')
```

While this could work, it would be even better to implemented `AsynLoading` as a [pattern matchable type](https://pattern-matching-with-typescript.alabor.me/) encapsulating it's data and allowing its extration solely throught pattern matching.

## Standalone Library

While `redux-entities` could work as a standalone library with a bit of work, it is recommended to use `redux`, as it integrates easily with it.
