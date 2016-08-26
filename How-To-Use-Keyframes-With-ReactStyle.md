```js
import {
    reactStyle
} from 'react-atomic-molecule';

const Styles = { 
    loading: reactStyle({
        animation: ['spin 1s infinite linear']
    }), 
    spin: reactStyle([
        {   
            transform: ['rotateZ(0deg)']
        },  
        {   
            transform: ['rotateZ(360deg)']
        }   
    ],['@keyframes spin','0%','100%'])
};
```