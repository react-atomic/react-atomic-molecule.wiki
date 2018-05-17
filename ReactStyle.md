## React Style feature
Most of CSS use case.
* Inline style
* CSS selector
* [Server side support](https://github.com/react-atomic/react-atomic-molecule/wiki/%5BReact-Style%5D-Server-side)
* Keyframes
* Media query
* CSS hack

## React Style codesandbox
* https://codesandbox.io/s/03j05q5kjn

## React Style parameters (Basic Usage)

https://github.com/react-atomic/react-atomic-molecule/blob/master/src/lib/styles/index.js#L23

```
import {reactStyle} from 'react-atomic-molecule';

reactStyle({...css}, css-selector, css-id);
```

### CSS
* CSS style in javascript hashmap.

### CSS Selector
* Any CSS selector.
* [How To Use Keyframes?](https://github.com/react-atomic/react-atomic-molecule/wiki/%5BReact-Style%5D-How-To-Use-Keyframes%3F)
* [How to create media query CSS?](https://github.com/react-atomic/react-atomic-molecule/wiki/%5BReact-Style%5D-how-to-create-media-query-CSS%3F)
* [How to use CSS hack?](https://github.com/react-atomic/react-atomic-molecule/wiki/%5BReact-Style%5D-How-to-use-CSS-hack%3F)
* [How to always force use inline-style](https://github.com/react-atomic/react-atomic-molecule/wiki/%5BReact-Style%5D-force-use-styles-to-inline)

### CSS ID
* Unique id to create css object, if empty will auto create one.

## How to use React Style?
### Inject
* Inject by SemanticUI Tag
   * https://codesandbox.io/s/03j05q5kjn
* Custom call inject function.
```
import {
    reactStyle,
    injectStyle
} from 'react-atomic-molecule';
injectStyle();
```

* [Lazy Inject](https://github.com/react-atomic/react-atomic-molecule/wiki/%5BReact-Style%5D-How-to-use-lazyInject%3F) 