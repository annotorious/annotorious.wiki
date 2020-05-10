To save annotations, you need an annotation server or database backend where you can store them.
Annotorious (as well as its sister project [RecogitoJS](https://github.com/recogito/recogito-js)) __do not 
include their own storage solution__. They provide __the user interface functionality__ for annotation 
__only__. To store annotations, you need to connect them to your own backend, using the [API](https://github.com/recogito/annotorious/wiki/API-Reference).

When an annotation is created, updated or deleted by the user, Annotorious emits the following events 
through the API:

- `createAnnotation`
- `updateAnnotation`
- `deleteAnnotation`

You need to subscribe to these events, and execute the corresponding write operations to your backend. 

```javascript
anno.on('createAnnotation', function(annotation) {
  // This part depends entirely on how your backend works
  axios.post('http://www.example.com/annotations/).then(response => console.log('Stored.'));
});
```

## Using Cloud Storage Services

