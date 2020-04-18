Annotorious is a mixed vanilla JavaScript/React application. Shape rendering and interactive drawing
is implemented in [SVG](https://developer.mozilla.org/en-US/docs/Web/SVG). The editor popup window is a React component imported from [@recogito/recogito-client-core](https://www.npmjs.com/package/@recogito/recogito-client-core), an npm package providing core web annotation components.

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

- `index.js` is the main application file. It implements the external JS API, prepares the image element
  by wrapping it in a container DIV, and initializes the `ImageAnnotator`.
- `ImageAnnotator.jsx` is a React Component that forms the head of the application. It manages application
  state and instantiates: a) the `AnnotationLayer`, which manages image overlays, drawing and selection; and b)
  the `Editor`, the popup window that opens when selecting an annotations. `Editor` is __not__ part
  of Annotorious. But is an external dependency, imported from 
  [recogito-client-core](https://www.npmjs.com/package/@recogito/recogito-client-core). 
- `ImageAnnotator.scss` contains the styles. Those are primarily for the annotation layer. The popup styles
  are also imported from [recogito-client-core](https://www.npmjs.com/package/@recogito/recogito-client-core).

### · annotations

The `annotations` subfolder contains the `AnnotationLayer` class, which pulls all the string for rendering
annotations and drawing new ones.

`RectFragment` contains a range of utility functions for dealing with W3C WebAnnotation 
[Fragment Selectors](https://www.w3.org/TR/annotation-model/#fragment-selector) for rectangular 
Media Fragments, and drawing them as SVG shapes.

### · selection