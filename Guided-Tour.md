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
```

- `public` holds a test HTML host page with a demo image, and JSON file with a single annotation 
  in [W3C Web Annotation]() format