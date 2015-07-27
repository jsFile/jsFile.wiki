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

####Required technologies


####API
#####isSupported property
````js
jDoc.isSupported; //true or false
````

#####config() method
returns jDoc instance
````js
jDoc.config(options);
````
`options {Object}` - object with your custom settings:
 * `workerPath {String}` - path to files used in jDoc WebWorkers. Default: `''`
 
#####read() method
returns [Promise](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise) object
````js
jDoc.read(file).then(
    (jDocument) => {...your success handler...},
    (error) => {...your error handler...}
);
````
`file` {[File](https://developer.mozilla.org/en/docs/Web/API/File) | [Blob](https://developer.mozilla.org/en/docs/Web/API/Blob)}

`error` {[Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)} - object contains description of the error in `error.message` property

`jDocument` - object contains result of jDoc parsing. For more details see [jDoc Document](https://github.com/webschik/jDoc/wiki/Getting-started#document) object

#####validateUrl() method
returns true or false value. Utility method for URL validation. Might be helpful in development of custom jDoc engine  
````js
jDoc.validateUrl(url)
````
`url {String}`

#####getEngine() method
returns `Engine` object or `null`. This method finds an engine that support `file` type.
````js
jDoc.getEngine(file)
````
`file` {[File](https://developer.mozilla.org/en/docs/Web/API/File) | [Blob](https://developer.mozilla.org/en/docs/Web/API/Blob)}

#####defineEngine() method
returns `Engine` object or `null`. You can create your own documents engine for jDoc.
````js
jDoc.defineEngine(name, mime, properties)
````
`name {String}` - name of engine

`mime {Array}` - array of supported mime-types

`properties {Object}`. jDoc will create `Engine` instance with `properties` for engine prototype.

#####mimeTypes property
It's an array that contains list of supported mime-type in jDoc engines.
````js
jDoc.mimeTypes; // [...supported mime-types...]
````

####Document
In examples I will use `jDocument` variable from success callback of `jDoc.read()` method:
````js
jDoc.read(file).then(
    (jDocument) => {
        //...your code...
    }
);
````

#####Document.elementPrototype
Static property. It contains base structure for each element in parsed Document
````js
{
    "children": [],
    "style": {
        "position": "relative",
        "boxSizing": "border-box"
    },
    "properties": {
        "tagName": "DIV",
        "textContent": ""
    }
}
````

#####html() method
returns [DocumentFragment](https://developer.mozilla.org/en/docs/Web/API/DocumentFragment) with converted jDocument tree to HTML
````js 
jDocument.html();
````

#####json() method
returns JavaScript object with parsed document tree
````js 
jDocument.json(); // {name: '', language: '', pages: [...]}
````

#####page() method
returns parsed page by index
````js
jDocument.page(0);
````

#####language property
returns main language of parsed document
````js
jDocument.language; // String
````

#####name property
returns name of parsed document
````js
jDocument.name; // String
````

#####wordsCount property
returns number of words in parsed document
````js
jDocument.wordsCount; // Number
````

#####length property
returns number of pages in parsed document
````js
jDocument.length; // Number
````

#####zoom property
returns zoom value of parsed document
````js
jDocument.zoom; // Number
````


#####isEmpty property
returns `true` or `false` if parsed document has any pages or not
````js
jDocument.isEmpty; // Boolean
````


####Creating custom engines