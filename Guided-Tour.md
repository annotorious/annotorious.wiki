Below is a (slightly simplified) overview of the project structure. 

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
  |- SVGConst.js
  |- index.js
```

## · public

Holds a test HTML host page with a demo image, and JSON file with a single test annotation in [W3C Web Annotation]() format.

## · src

The project source folder, with the key entrypoint classes.

- `index.js` is the main application file. It implements the external JS API, prepares the image element
  by wrapping it in a container DIV, and initializes the `ImageAnnotator`.
- `ImageAnnotator.jsx` is a React Component that forms the head of the application. It manages application
  state and instantiates:
  1. the `AnnotationLayer`, which manages the image overlays, drawing and selection
  2. the `Editor` popup window, which is imported from the external `recogito-client-core` package 