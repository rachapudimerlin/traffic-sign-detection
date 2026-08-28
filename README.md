# RoadSight — Traffic Sign Detection Demo

A responsive front-end traffic-sign detection interface built with vanilla HTML, CSS, and JavaScript. It provides image upload and webcam input flows, an animated scanning state, and sample detection results.

> This is a UI demonstration. Its predictions are simulated in the browser; it does not include a trained machine-learning model.

## Features

- Upload JPG, PNG, or WEBP road images
- Use a webcam feed (with browser permission)
- Animated analysis and sign bounding-box overlay
- Responsive interface for desktop and mobile
- No dependencies or build tooling required

## Run locally

Open [index.html](index.html) in a modern browser. For webcam access, serve the directory from a local web server because most browsers require `localhost` or HTTPS for camera access.

For example, with VS Code's Live Server extension, choose **Open with Live Server** on `index.html`.

## Project structure

```
index.html   # Page structure
styles.css   # Responsive visual design
script.js    # Input handling and detection simulation
```

## Connecting a real model

Replace the sample data in `script.js` with calls to an inference API or a browser-compatible model such as TensorFlow.js. Pass detected labels, confidence scores, and bounding-box coordinates into `showResults()` to render live predictions.

## License

Free to use for learning and prototyping.
