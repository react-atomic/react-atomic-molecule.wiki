```
@media (min-width: 48em) {
   .home-menu ul {
      float: right;
   }
}
```
## RWD config
https://github.com/react-atomic/react-atomic-molecule/blob/master/src/config/styles/rwd.js

## With React Style
```
import {min, reactStyle, SemanticUI} from 'react-atomic-molecule';

const app = props =>
<SemanticUI styles={Styles.menu} />

const Styles = {
   menu: reactStyle(
      {float: 'right'},
      [min.md, '.home-menu ul']
   )
};
```