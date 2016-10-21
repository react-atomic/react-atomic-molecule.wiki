```js
import { lazyInject } from 'react-atomic-molecule';

const ICON_X = (props)=> {
    injects = lazyInject (
        injects,
        InjectStyles
    );
    return (<SemanticUI
        styles={injects.line}
     />);
};
export default;

let injects;
const InjectStyles = {
    line: [{
        position:'absolute',
        left:'50%',
        top:'50%',
        transform: ['translate(-50%,-50%) rotate(45deg)']
    }],
    line2: [{
        transform:['rotate(90deg)']
    }]
};
```