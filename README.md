# Leaflet.ITUzones
### What is this?
Draw a ITU zones lines and labels.
>*ITU zone is a division of the entire earth's surface into a total of 90 zones , which is used in amateur radio .*
### Demo anyone?
[Have a look](https://ha8tks.github.io/Leaflet.ITUzones/examples/)
### Usage example
Include the Leaflet.VectorGrid, text-images, ituzones javascript file:
```html
<script src="https://unpkg.com/leaflet.vectorgrid@1.3.0/dist/Leaflet.VectorGrid.js"></script>
<script src="https://cdn.jsdelivr.net/npm/text-image@0.7.0/dist/text-image.js"></script>
<script src="https://ha8tks.github.io/Leaflet.ITUzones/src/L.ITUzones.js"></script>
```
After instantiating the map:
```js
L.ituzones({
	color : 'rgba(0, 0, 255, 0.6)'
}).addTo(map);
```
### Options
- **color**: The color of the lines and labels. Default `rgba(0, 0, 255, 0.6)` 
