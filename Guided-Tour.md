Annotorious is a mixed vanilla JavaScript & React application. Shape rendering and interactive drawing
is implemented in [SVG](https://developer.mozilla.org/en-US/docs/Web/SVG). The editor popup window is a React component imported from [recogito-client-core](https://www.npmjs.com/package/@recogito/recogito-client-core), an npm package providing core web annotation components.

Below is a (slightly simplified) overview of the project layout. 

``` 
- /public
  |- 640px-Hallstatt.jpg
  |- annotations.w3c.json
  |- index.html
- /src
  |- /annotations
  |  |- AnnotationLayer.js
  |  |- RectFragment.js
  |- /selection
  |  |- EditableRect.js
  |  |- RubberbandRect.js
  |  |- RubberbandRectSelector.js
  |- ImageAnnotator.jsx
  |- ImageAnnotator.scss
  |- index.js
```

## · public

Holds a test HTML host page with a demo image, and JSON file with a single test annotation in [W3C Web Annotation]() format.

## · src

The project source folder, with the key entrypoint classes.

- __index.js__ is the main application file. It implements the external JS API, prepares the image element
  by wrapping it in a container DIV, and initializes the __ImageAnnotator__.
- __ImageAnnotator.jsx__ is a React component (attached to the container DIV) that forms the head of the
  application. It holds application state and instantiates: a) the __AnnotationLayer__, which handles image
  overlays, drawing and selection; and b) the __Editor__ popup that opens when selecting an annotations.
  __Editor__ is __not__ part of Annotorious, but an external dependency from 
  [recogito-client-core](https://www.npmjs.com/package/@recogito/recogito-client-core). 
- __ImageAnnotator.scss__ contains the styles for the annotation layer. (Popup styles are also imported
  from [recogito-client-core](https://www.npmjs.com/package/@recogito/recogito-client-core).

### · annotations

The __annotations__ subfolder contains the __AnnotationLayer__ class, which appends an SVG element to the
application container DIV (positioned in front of the image) and pulls the strings for rendering
annotations and drawing new ones.

__RectFragment__ contains a range of utility functions for dealing with W3C WebAnnotation 
[Fragment Selectors](https://www.w3.org/TR/annotation-model/#fragment-selector) for rectangular 
Media Fragments, and drawing them as SVG shapes.

### · selection

__selection__ is where all the selection tool implementations live. At the moment, there is only one selection
tool for selecting rectangle selections, using a "rubberband" metaphor (click defines a border, drag pulls the opposite box of the corner). The selection tool implementation is split in three parts:

- __RubberbandRectSelector.js__ is the main selection tool entry point and handles the drawing lifecycle.
- __RubberbandRect.js__ contains the SVG drawing code for the rubberband
- __EditableRect.js__ contains the code needed for moving and resizing an existing rectangle selection.