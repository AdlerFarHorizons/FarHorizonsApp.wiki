### Status logged after each work session
**Entries in _Reverse_ order - most recent first**

####Sept 5, 2014 - Lou N

Added a new controller and view with route named /track and only an index view. The page consists of an OpenLayers 2 vector layer example adapted to use OSM instead of WMS, with a lame list of available tracks below that.

Note that currently the javascript served is coded in coffeescript. It was actually adapted in javascript and then converted directly with js2coffee. There are comments about this in the code, including how to use the javascript file instead.

The OpenLayers javascript library has its own folder in the vendor/assets/javascripts directory which is called out in a directive in app/assets/javascripts/application.js

Here's what I would suggest:

1. Update the library to OL3 and try to do the same thing with the new version.

2. "lineFeature" is the model for a track where openLayers point objects are created and added ("push" method) to an array "pointList" in a loop. I assume OL3 will have a similar method of doing this. Move the starting point to Koerner or something.

3. Load a kml file-based track.

4. Get the pointList directly from the server as an array of lat,lon,alt 3-tuples. I'll set up an api to deliver this.
