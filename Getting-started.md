####Include jDoc to your project
You can include jDoc in your project in different ways:
#####As independent file from
````
dist/jdoc.js
````
and use an object in global namespace
````js
window.jDoc
```` 
#####As CommonJS module
````js
var jDoc = require('dist/jdoc');
```` 
#####As ES6 module
````js
import * as jDoc from 'dist/jdoc';
```` 