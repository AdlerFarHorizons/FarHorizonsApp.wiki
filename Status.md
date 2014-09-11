### Status logged after each work session
**Entries in _Reverse_ order - most recent first**
####Sep 11, 2014 - Lou N

Had trouble starting up the server and tried several things to fix bundler errors suggesting a conflict between the debugger and the ruby version we're using. No idea why I suddenly had this problem, but in the end, installing a missing library package to the system fixed it and was able to bundle install successfully:

`sudo apt-get install libsasl2-dev`

[Commit 35ff57b](https://github.com/AdlerFarHorizons/FarHorizonsApp/commit/35ff57b53ec0e070991201c2a4de66fd50691ed1) incorporates an example of GET'ing data from the server using one of the jQuery shorthand methods for Ajax calls. All ground tracks are pulled in and the coordinates of the last point of the first track is extracted and displayed in text on the page by directly addressing HTML elements through jQuery. The full downloaded object is logged to the javascript console.

I prefer coffeescript to javascript and didn't update the javascript version (track.js.bak) file this time. It's easy though, with the converter at js2coffee.org. Just paste the coffeescript code snippet into the right hand window and you get the js (but without my illuminating comments) which you can add to the js file version if that's what you want to work with.

A good reference for jQuery methods is the jQuery API documentation itself. Here's the page listing jQuery.getJSON() and the other shorthand methods:

[http://api.jquery.com/category/ajax/shorthand-methods/](http://api.jquery.com/category/ajax/shorthand-methods/)

One strange thing is happening though: The track.js is apparently being loaded twice as evidenced by duplicate console entries. I tried a few things but couldn't get the page to load once without leaving the OpenLayers display blank. I suspect it has something to do with OpenLayers javascript directly writing to the div rather than through jQuery or the rails helper functions. No worries for now. 

####Sept 5, 2014 - Lou N

Added a new controller and view with route named /track and only an index view. The page consists of an OpenLayers 2 vector layer example adapted to use OSM instead of WMS, with a lame list of available tracks below that.

Note that currently the javascript served is coded in coffeescript. It was actually adapted in javascript and then converted directly with js2coffee. There are comments about this in the code, including how to use the javascript file instead.

The OpenLayers javascript library has its own folder in the vendor/assets/javascripts directory which is called out in a directive in app/assets/javascripts/application.js

Here's what I would suggest:

1. Update the library to OL3 and try to do the same thing with the new version.

2. "lineFeature" is the model for a track where openLayers point objects are created and added ("push" method) to an array "pointList" in a loop. I assume OL3 will have a similar method of doing this. Move the starting point to Koerner or something.

3. Load a kml file-based track.

4. Get the pointList directly from the server as an array of lat,lon,alt 3-tuples. I'll set up an api to deliver this.