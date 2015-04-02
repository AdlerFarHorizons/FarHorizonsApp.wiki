### Status logged after each work session
**Entries in _Reverse_ order - most recent first**
####Apr 1, 2015 - Lou N

Finally have a working bare-bones tracking page (/tracker) based on OpenLayers 2 with hardware drivers that generate simulated GPS and APRS receiver output just as the actual hardware will. The drivers deliver data through an API and the browser retrieves only new data and updates the vector overlay layers with a setInterval() callback. This should illustrate how to interact with the server.

First priority is to document this to help others get it up and running to develop features, alternate pages, etc.

Still need lots of basic features, including, but not limited to:
* Prediction track served from db rather than a local file.
* Pop-ups on track points.
* Feature chooser (OL-provided layer chooser not adequate)
* More map tiles in the local cache and an executable to update them.
* Balloon/vehicle info box
* Charts
* db-based chat feature.
* Push-based updates instead of browser-based polling using open-source slanger push server.

####Nov 29,2014 - Kit N

Went through the track_example coffeescript file line by line, checking if things are "translated". Got to around line 125, where I hit some bigger issues.

First (line 30+): styles on the ol3 documentation is not actually documented yet. There is a link "redirect loop" type of thing, where the ol.styles.Styles's methods doesn't actually have an entry yet. There was an example somewhere else on the ol3 website with the styles syntax for color and width. That's it, nothing else about style. So, I defined the styles, and just put in color and width. The line thickness/stroke style is still missing.

Second:
The JS console actually was helpful this time, although it spits out errors about the "highcharts.js"undefined function or something, it did help pinpoint bad functions as I was trying different combinations of guesses at ol's function implementations and names. However, the geom.lineString, geom.Point and related have a list of args that it takes to create that list. But, getting it to display is a whole another issue. JS doesn't throw any exceptions, so I just must not be calling something correctly for the geometry to show. There are other helpful posts on stackexchange.com that gives a few examples. Without changing the order of the code too much, I wasn't able to implement much of them. Maybe I'll take a look at this next time.

Third:
UI icon/buttons.
ZoomSlider works! I still can't find the function to get the switching layers button yet. It's probably in the API docs somewhere, but after half an hour of searching for it, I think I'm going to leave it for next time also. Maybe I'll just chance upon it in the future. 

People (others on the internet) seem to be having some successes with ol3, because example snippets are beginning to pop up from other people. 

On the update loop: requestAnimationFrame errors popped up in the js console. decided to google it, and it seems to just be able to loop over things again and again based on how fast your computer processes each loop. I don't know if this app needs that much updating, but it can be considered.

Pushed a commit to "temp" branch.

####Sept 28, 2014

Spoke too soon on last update. Found out Kit's work on starting an OpenLayers3 tracking page was actually quite a good start. Re-organized some files for "the Rails Way" and for clarity and started to look at Kit's tracking_home/index.html.erb file. Have some ideas on where to go with it. BTW, OpenLayers apparently filled out their website on OL3. Lots of examples that weren't there a while ago. Anyway, here's the re-org summary:

1. Cherry picked Kit's OL3 commits from 'temp' into 'lou' to see what re-organization of files and requires is actually necessary. Definitely on the right track, but a few changes were necessary. See [f5d698a](f5d698a0e8264620c5677b5cceb7482a282d3eeb), [901bbfa](901bbfadaab8f1f9cbdb72af9fb57226eadbb658), [d473a8](d473a809794a3e45d9fe4d7e1e0f70efc0bd2bdf), [04cc7da](04cc7da5739c101a08b2efc01d0de3b615b81721).
2. [3fa38e5](3fa38e5261ad6459f0b4022f65d287fb1a19fe6d) shows where images should be stored and how to address them. Actually, we should organize the images folder into subdirectories, but that can be done later.
3. [c78cb69](c78cb698500a8249330f44e43201f8e4452568c7) shows how javascript files can be organized into subdirectories of app/assets/javascripts. I put all the tracker_home page-related js into it's own subdirectory. Rails doesn't care, so no code change was necessary.

####Sept 24, 2014 - Lou N
Finally took quick look at Kit's commits to "develop" branch and it looks like it might have been too ambitious and at the least, some re-organization is needed. Also conversion to OL3 may not be a good idea at this time since there's so little out there on it as Kit has pointed out. So...

Re-organized the branches:
* Renamed Kit's "develop" branch state to "temp" as an experimental branch for OL3 conversion
* Reverted "develop" back to before Kit's commits.
* Created "kit" and "lou" working branches as copies of reverted "develop" branch.

Need to look more closely at Kit's latest commits and see what specifically needs to change and figure out what exactly was done.

####September 23, 2014 - Lou N
Figured out a couple of important things on the OL2 example page:
* How to add points **in place** to the vector layer track feature after it's been added to the layer.
* How to **update the vector layer only (without refreshing the whole page).**

####September 17, 2014 - Kit N
New index.html.erb made, ol3-compatible. The ol2 index.html.erb gets moved to oldindex.html.erb<br/>
Moved ol3.js and ol3.css to proper locations, made sure it gets downloaded on load.<br/>
Added ZoomSlider (layer switching function gone? Moved? It's somewhere, just need to find it in API docs.)<br/>

Figuring out what to do before implementing it.<br/>
There's no good tutorial for ol3, most working examples online are in ol2.<br/>
geoJSON seems to be similar to KML, except it can store multi-point+line segment arrays and plot it all at once. Problem is that you're loading the entire file over and over again.<br/>
The point by point approach:<br/>
There must be better ways to do this, this is just ugly coding. But here's what will happen.<br/>
Initial load:<br/>
Grab the existing points/ground tracks.<br/>
All of the tracks are made of points and line segments between points.<br/>
create n point features for each point, and create n-1 line features.<br/>
Draw all current points/line segments.<br/>

Update:
Grab new point.
Make two new ol features: Line and point
draw those.
update again after some time interval.

####September 14, 2014 - Kit N
#####OL3 installation solved!
First, CLONE THE OL3 REPO with the git files, it complains if you just download it.
following requirements.txt, do the following:<br/>
* sudo pip install pystache <br/>
* go to http://closure-linter.googlecode.com/files/closure_linter-latest.tar.gz && unzip and cd into it<br/>
* sudo ./setup.py install<br/>

Out of instructions, time to Google.<br/>
* python build.py (fails)
* https://groups.google.com/forum/#!topic/ol3-dev/wAHf6zmU9O8
* npm install
* python build.py (succeeds)
* In the previously empty build folder, there is now info.json, ol.css, ol.js, and ol-debug.js
 ./build.py test && ./build.py serve
* localhost:3000/test shows a bunch of tests passed. So it works.

Now for the real test. <br/>
Copy the ol.js and ol.css into apache2 directiory, start up server.
copy and pasted the example code on openlayers website into index.html, changing the paths from "http://...ol.js" and "http://...ol.css" to my local copy of ol.js and ol.css
opened localhost:80 in chrome, map shows up.
checked it against the example with the linked olj.s and ol.css, they're identical.


Now, if the example accesses ol.js and .css at http://openlayers.org/en/v3.0.0/build/ol.js (and .css), why didn't I just copy if off that link? Wow, what a waste of time.

I wonder how broken things will get once I replace the old ol.js with the new one...

####September 12, 2014 - Kit N
commit be313ddfa4b96f251b10cf5e670604810777255d
Tracking functions should now be accessed through localhost:3000/tracking_home (page inside rails view) instead of localhost:3000/tracking (inside public dir)

(controller tracking_home added)

SORTING THE FILES:
"In previous versions of Rails, all assets were located in subdirectories of public such as images, javascripts and stylesheets. With the asset pipeline, the preferred location for these assets is now the app/assets directory. Files in this directory are served by the Sprockets middleware." -rubyonrails.org
I tried to leave the stuff in /public/, and access stuff with the path pointing there. Rails doesn't like it, and spits pages of error at me. The following solves the main parts of the "moving stuff around and sorting files" process. 


(works, but ugly) consolidated styles.css, cb_style3.css, and tabs_style2.css into one file (file start/end commented) at /app/assets/stylesheets/tracking_home.css.scss  

(works) highcharts.js, testChart.js, Jquery.js and jquery.cookies.2.2.0 moved over to /vendor/assets/javascript
these are then called through app/assets/javascript/tracking_home.js.coffeescript 

(works...?) ajax.js returns "vendor/assets/javascripts/ajax.js has a invalid UTF-8 byte sequence" error. Is something wrong with the file? Downloaded a new ajax (file says V2.5) and pasted in /vendor/assets/javascript

(works, but ugly) trackerFunctions2 and chatbox2 placed in /app/assets, which loads with EVERY page. Rails is supposed to load /vendor/assets/*, /lib/assets/*, and /app/assets/*, only when I //= require <filename>, but it lied (?) and only (on require) loads stuff in /vendor/assets/*, and (automatcally) loads all /app/assets stuff.

Notes:
OL3: The package looks strange. There is no ol3.js to put into the rails app. Included are folders like css/, config/, bin/. Also, there is a very un-helpful readme file, and build.py? Don't quite understand how this works yet. Did not copy this over onto the app, ol2 stuff is still unmodified in app.

It seems like stuff like .kml files still need to be in the /public/ file. There doesn't seem to be a good place to put those. It is accessible from within the .html.erb file by giving the localhost:3000 path.

Only the files directly included in the the head of the /public/tracking/index.html file was moved. There are still one or two files that are required (by something somewhere that has functions that I don't quite know of) that aren't moved. The chorme console just says those files aren't found, but I couldn't find what calls for those files. 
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