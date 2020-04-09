## Initializing Annotorious

Initialize an Annotorious instance on an image with 

```javascript
var anno = Annotorious.init(config);
```

The configuration must be an object with the following properties:

| Property    | Value                                                                         | Default |
|-------------|-------------------------------------------------------------------------------|---------|
| `image  `   | __REQUIRED__ the IMG element to make annotate-able or, alternatively, the ID of the element | -       |

<br/><br/>

## Instance Methods

### `addAnnotation(annotation)`

Adds an annotation programmatically. The annotation format is that of the 
[W3C WebAnnotation model](https://www.w3.org/TR/annotation-model/). At the moment, 
Annotorious only supports the `FragmentSelector` with an `xywh=pixel` fragment. (This
is work in progress after all :-)

| Argument     | Value                                         |
|--------------|-----------------------------------------------|
| `annotation` | the annotation object in WebAnnotation format |

<br/>

### `removeAnnotation(annotation)`

Removes an annotation programmatically. 

| Argument     | Value                                         |
|--------------|-----------------------------------------------|
| `annotation` | the annotation object in WebAnnotation format |

<br/>

### `loadAnnotations(url)`

Loads annotations from a JSON-LD source. The method returns a promise, in 
case you want to do something after the annotations have loaded.

```javascript
anno.loadAnnotations(url).then(function(annotations) {
  // Do something
});
```

| Argument  | Value                                    |
|-----------|------------------------------------------|
| `url`     | the URL to HTTP GET the annotations from |

<br/>

### `getAnnotations()`

Returns all annotations, according to the current rendered state. 

<br/>

### `on(event, callback)` 

Subscribe to an event. (See [Events](#events) for the list.)

| Argument   | Value                                          |
|------------|------------------------------------------------|
| `event`    | the name of the event                          |
| `callback` | the function to call when the event is emitted |

<br/>

### `off(event[, callback])`

Unsubscribe from an event. If no callback is provided,
all event handlers for this event will be unsubscribed.

| Argument   | Value                                       |
|------------|---------------------------------------------|
| `event`    | the name of the event                       |
| `callback` | the function used when binding to the event |

<br/><br/>

## Events

### `createAnnotation(annotation)` 

Fired when a new annotation is created from a user selection.

| Argument     | Value                                      |
|--------------|--------------------------------------------|
| `annotation` | the annotation in W3C WebAnnotation format |

<br/>

### `updateAnnotation(annotation, previous)`

Fired when an existing annotation was updated.

| Argument     | Value                                  |
|--------------|----------------------------------------|
| `annotation` | the updated annotation                 |
| `previous`   | the annotation state before the update |

<br/><br/>
