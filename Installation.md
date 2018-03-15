# Install

## Using _Yarn_
```sh
yarn add brodeuralexis/redux-entities#1.0.0
```

## Using _NPM_
Still using _NPM_ ?  Check out [_Yarn_](https://yarnpkg.com/en/) !
```sh
npm install --save brodeuralexis/redux-entities#1.0.0
```

# Import

```ts
// ...
import { entities } from 'redux-entities'
// ...

export const reducer = combineReducer({
  // ...
  ...entities
})

// ...
```

