## 1. Initial setup
For first time setup, follow the README.MD file on the main code page. This config setup details how to configure the code for use in different circumstances.

## 2. Configuration
### 2.1 Map area
Use http://boundingbox.klokantech.com/ to obtain bounding box coordinates. 

Drag the box around the desired area. Then go to the bottom-left hand corner and select 'CSV' from the dropdown menu.

The four sets of coordinates displayed should then entered into /js/userconfig.js

### 2.2 Displaying bike paths and infrastructure with Mapbox
Next we need to obtain the data for our map. If you don't want to display existing bicycle infrastructure on your map, skip this section.

1. Log in to or create a new [Mapbox](https://www.mapbox.com/) account.

2. Visit http://overpass-turbo.eu/. This is where we are going to get our data for displaying bike infrastructure. The default Mapbox layers (v7 at time of writing) do have some bicycle data already included, but they are only visible at low zoom levels. 
At overpass-turbo you need to specify what data you want and the engine will automatically collate it for you. Decide what bicycle infrastructure you need for your map and find the corresponding Openstreetmap tags on this wiki page: https://wiki.openstreetmap.org/wiki/Bicycle
Then use the overpass-turbo wizard to create .geojson files that you can download. You can either save everything in the one .geojson file (recommended) or generate separate files for each type of bike infrastructure.

3. Go to Mapbox Studio in your account and navigate to the 'tilesets' page. Click 'create new tileset' at the top and upload your .geojson file when prompted by the dialogue box.

4. Navigate to the Mapbox 'styles' page.