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

####API
#####config() method
returns jDoc instance
````js
jDoc.config(options);
````
`options` - object with your custom settings:
 * `workerPath` - path to files used in jDoc WebWorkers. Default: `''`
 
#####read() method
returns [Promise](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise) object
````js
jDoc.read(file).then(
    (jDocument) => {...your success handler...},
    (error) => {...your error handler...}
);
````
`file` - [File](https://developer.mozilla.org/en/docs/Web/API/File) or [Blob](https://developer.mozilla.org/en/docs/Web/API/Blob) object

`error` - [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) object that contains description of the error in `error.message` property

`jDocument` - object that contains result of jDoc parsing. For more details see [jDoc Document](https://github.com/webschik/jDoc/wiki/Getting-started#document) object