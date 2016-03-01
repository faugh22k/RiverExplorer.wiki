# March 1 - March 8 2016

**Todo**
* Continue getting up to speed on d3
* Search for data to use for our map
   * This should involve looking at our current streamscode data to check for possible incompatibility 

**Resources**

Tutorials
 * Map tutorial/example: https://bost.ocks.org/mike/map/
    * Additional d3 tutorials: https://bl.ocks.org/mbostock 
 * Slideshow tutorial: http://maptimeboston.github.io/d3-maptime/#/

General
 * https://www.toptal.com/javascript/a-map-to-perfection-using-d3-js-to-make-beautiful-web-maps
    * http://leafletjs.com/ (alternate to google maps, a more flexible/open raster mapping library, can be used with d3)

Data
 * http://www.naturalearthdata.com/
 * http://sunlightfoundation.com/
 * http://www.data.gov/ 
 * https://github.com/mbostock/d3/wiki/Geo-Projections

***

# Project Resumed!!! :D

**Current Primary Goals**
 * Map Overlay
    * Likely bring all drawing from Raphael into our mapping/visualization library, d3
 * Data Export

***

# Final Week
## Kim

* Tidy
* Expand Documentation/Readme
* Demo Video

## Jingjing

**Project Ending Point**

* Fix obvious bugs (light from heaven, remove mismatching dates/altitudes)
* Clean up code
* Document code

**Report**
* God is no longer shooting birds. I traced through the process and found the heaven light is when the y coordinates are mapped to negative numbers, might be related to the projection/field function. I decided to kill the light before it is drawn, fells like an easier fix than to trace through the projection.
* Cleaned up the display and centered the canvas, removed weird blank spaces etc. Made it cleaner to look at.

# April 8th to April 22th
## Kim
**Todo**
* Fix habitat improvement inconsistency
* Investigate the not-really-a-tree problem, especially in light of Deerfield watershed

**Report**
* I fixed the tree structure problem!
   * Xiaojian gave us a file specifying the tree structure used by the algorithm
   * I wrote python scripts to update our data to reflect that structure
      * (this updates our streamscode file, which is used as input to our convertToJSON script. The ties broken version is named separately)
   * This initially created some problems: after I (seemingly) got the scripts working, our networkExplorer showed multiple disjoint where we used to have one complete network. 
      * (this was the state as of last week)
      * After combing through data in the tool and in each of the data files, I discovered that the format of the tree specifying file was different than I had thought (this resulted in my scripts missing some child nodes)
   * Our JSON data is now fixed! Our networkExplorer no longer has the problems in the Deerfield watershed. 
      * As far as I can see, the occasional inconsistencies we were finding have all been resolved. 
   
The newest data file is on dropbox (BarrierAndStreamInfoOpt.json). 

The habitat gain calculation inconsistency is also fixed. Now, the habitat gain is calculated purely relative to the subnetwork (as opposed to including accessibility coming in from the root, or other parent node). 

## Jingjing
**ToDo**
* Things to experiment with:
   * Half life
   * Number particles per frame
   * Removal of particles 
   * Have birds land
* Light from heaven
* Throw out things larger than certain distance
* Possibly work with the grid interpolation if there is time and the experimentation visual results are not fruitful

**Report**
* fixed the "bird overflow" bug: it was because the bird number at each station was not reset to 0 after each night...(i.e. land the birds after each round of readings) and without that, the previous flying birds are always in the sky and the reading from the next day gets added to the previous day too. The deletion didn't work because the total amount of birds that are supposed to be there was miscalculated.
* now the birds are finally sane... the migration movements happen in waves, and there are finally quiet moments, and they don't seem to be massive bird invasion anymore. 
* The original half life seems to be okay.
* Changed the input data structure, now each station holds its own data sorted according to sunset date. and at each round of updateRadarData, one reading from each station is considered (ignored if it is wind). 
* used when.js on loading csv file too so it doesn't block (but there is nothing to show before csv loads anyway, just in case there can be other things running during loading)
* God is still shooting birds, I narrowed it down to the field function which is sometimes undefined in the original code.I tried to bypass the undefined function and that causes more light from heaven. Did not trace further details because I kind of like this bug :p maybe I will leave it as the very last task...
* threw out things outside of certain radius, now the squares are gone.

# April 1st to April 7th
## Kim
**ToDo**
* Tidy up code overall (before moving on to adding other features)
   * Clean up unneeded code that accumulated while fixing zoom. 
   * Update comments
* Try to test for any bugs in advance of adding new features. 
* Start looking into details for adding map overlay. 

**Report** 
* Code tidied!
* Found an inconsistency with habitat gain display. 
   * When storing the original habitat of a subnetwork we use the accessibility that is coming into that subnetwork (we don't start with accessibility of 1). 
   * This means that when we select the subnetwork directly and now the starting accessibility is 1, we see a habitat gain before we have changed the budget. 
   * I'm changing the way we store the original habitat of a subnetwork to fix this inconsistency. 
* Started looking over map overlay. 
 
## Jingjing
**ToDo**
*debug, and make bird density to be proportional to each radar data

**Report**
* worked on debug the bug from last week
* found the bug: it was because the projection takes in parameters long lat instead of lat long...
* now the map looks more interesting, but the density difference is not obvious
* BUG: there are now more "light from the heaven", like once every few seconds, instead of just 1 at the beginning, might be some value out of bound thing


# March 25th to March 31st
## Kim
**ToDo**
* Rework zoom approach

**Report** 
 
I got zoom to work! It works, it works, it works!!! It zooms from center! :D :D :D 

## Jingjing
**ToDo**
  * Make bird count be proportional to each radar station

**Report**
  * added station object for each station to remember its own bird density and location
  * added new method to create birds according to location
  * changed the initialize & update to go through the list of stations each time when updating drawing
  * BUG: structure makes sense, but somehow birds location start with (0,0), somewhere along the way they all became (NAN, NAN) thus no bird is showing.

# March 11th to March 24th (+ Spring Break)
## Kim
**ToDo**
* Zoom zoom zoom zoom zoom

**Report**
* Zoom is better--it almost zooms from center.
   * I have a much better understanding of what is going on with the two coordinate systems, though I'm still trying to tweak zoom. 
   * The peculiar thing is that at the end of zoom, I calculate the new center point as a test. It is different from the previous center point, though I haven't figured out why. While messy, since we know the x and y difference between the two points, we can change our translation by half the difference. In theory, this should correct the problem and maintain the same center point (this does not work perfectly)

   * Essentially, we have two coordinate systems: 
      * the Network Coordinate System (the one with larger numbers, since its from the original GIS coordinates)
      * the Display Coordinate System (the one that is gotten by applying the scale to the Network Coordinate System)
   * The Display System should, in theory, correspond to pixels. However, it does not exactly do this. Technically, the display system specifies our ViewBox. After the original starting scale, the system changes as zoom increases and decreases. 


## Jingjing
**ToDo**

Explore the following see what can be done first

*reflect the change in number of birds

*show wind particles separately/as background

*fix dates

**Report**
* The animation is now updating the particle number shown on map to reflect the "tot_refl_med_nomask", using arbitrary proportion for now. It is updating the total number of birds moving at a time, not exactly density around each station. Need to work further on making the number different at different location.

* Filtered out wind data, now the particles only represent bird migration.

* Fixed the calculation error. 

* Changed bird dots' color to orange...not sure why, just for fun, and later background dots can be white so we can tell the difference.

* Next steps:
  * Work on bird number for each station

  * Tried to draw a separate set of wind particles, not successful yet, need to think more about where to start separating the bird/wind data. Right now, I am separating them by reading and checking each row. I feel there might be something that can be done when processing the csv file at the very beginning.

  * Not sure how the dates work exactly, need to go through code more when moving on to this task. Before fixing this it is hard to compare with the other website pictures to see if the bird movements make sense.

# March 4th to March 10rd
## Kim
**ToDo**
* Make Pan and Zoom as perfect as possible
   * This is a high priority because it makes a big difference when interacting with the network
* Make Canvas border appear around entire network drawing area
* Transfer events to svg area instead of whole page
* Continue tweaking colors
* general aim: tidy up all loose ends so we can create a branch with an initial version

**Report**
* Pan now moves with the mouse perfectly!
   * It does take a little longer to move than the mouse does, but the mouse ends up in the same position relative to the network as before the drag. 
* Border is not around entire network area
* Zoom is complicated and finicky 
   * (It's very important to user experience so fighting with zoom has taken up most of my week.) 
   * The best I've gotten thus far is having it zoom from the top left corner of the current display area. Getting it to zoom from the center should be easy, but due to svg/network coordinate relations, we get some very strange results.  

## Jingjing

**ToDo**
    
* look into how to extract and feed data
* make animation based on our csv data
* remove unnecessary server calls

**Report**

* added calculation for u v based on direction and speed
* extracted 4 rows of data per wave and fed into the interpolate function
* there is now animation based on our data yay!
* I also removed the server call.
    * at first I was trying to force the deferred promise to return 'success', so that later animation can continue
    * that did not work, not exactly sure why, but the promise returns does not trigger later cycles
    * then I created a new dummy promise each time and return that instead.And it worked! Now animation starts without server calls

* the bird moving pattern looks ... very interesting, looks like our birds are so much more active than the European ones. There is probably something wrong with my vector calculation, need to confirm what exactly the data units/meanings are.



# February 25th to March 3rd
## Kim
**ToDo**
   * Refine colors/overall display
      * Have different colors for: dams, crossings, action taken at dam, action taken at crossing
      * Consider decreasing stream width when deselected
      * Draw border around map area
   * Add events to map area instead of entire window
      * (only zoom/pan when the mouse is inside the map area)

**Report**
   * Changes to display:
      * Updated colors: 
         * (no action, action)
         * Crossings: yellow, turquoise 
         * Dams: orange, green
      * Streams draw slightly thinner when deselected
      * Barrier nodes draw larger than crossings
      * Draw border around canvas area
         * Apparently the canvas element and the svg one do not entirely line up
            * The right-most side extends past the drawing area 
   * Events and stealing them from the user
      * Added check for command and control keys so that we steal fewer actions.
      * Switching the event listeners themselves is still on the agenda 


## Jingjing
**ToDo**
  * Debug 
  * Explore how to use csv directly

**Report**
  * The JSON object bug is still there
  * Managed to load csv and sort according to time
      * added the library for handling csv files
      * added the function to compare entries, used in the sorting function

# February 17th to February 24th
## Kim
**ToDo**
   * Investigate accessibility correctness
      * if investigation leaves time, finish reworking accessibility calculations
   * Make translate move with mouse
   * Zoom from center, not top left corner  

**Report**
   * Finally tracked down the source of our not-sure-if-it-was-there bug!
      * I discovered that we had absolutely no dams in our network (in the website)
      * Our json file also had no dams, nor did our extracted network files (the ones that are converted to json)
      * After checking that there were indeed dams in our original data files, I combed through the script that extracts a subnetwork from the original files.
         * I found that our **subnetwork extraction script paired nodes to barriers incorrectly**, resulting in far higher passabilities.
      * new results: 
         * [original accessibility image](https://drive.google.com/file/d/0B9J8fUPP2SzZYjFwZ2FwNGpsVnc/view?usp=sharing)
         * [improved accessibility image](https://drive.google.com/file/d/0B9J8fUPP2SzZV1NUaWRyb3hpSEk/view?usp=sharing)
   * Pan now follows the mouse movement much more closely, and Zoom zooms from just about center. 

## Jingjing
**ToDo**
* Go through the async parts of the code and see what it is doing with the knowledge of when.js learned last week
* Figure out what to do next

**Report**

* The code basically uses when.js to sort the task order i.e the task dependency tree, basically promise.then.       
* The part where it calls to radar server to get data uses when.defer().         
      * when.defer() gives back a var usually called deferred, it is a computation(a group of a few steps) that is initially incomplete when declared. Usually this group of steps contain something async, they complete at some point later. This deferred typically has a single producer and some consumers. The producer gives the result of the whole group of steps, producer is usually the same component that created the Deferred. A consumer observes the result of the computation.   
       * In the code, updateRadarData returns d.promise, and it is not used anywhere, I feel we should be able to take out the server call and read in data directly from local json data. This should be the next experiment (planned to experiment on this, but stuck on a new bug that appeared after the JQuery bug is fixed sigh)

* Fixed(?) the JQuery bug!! I tried all kinds of syntax I found for querying JSON, and different versions of JQuery link and somehow when I returned to the original code ( which worked initially and stopped working ), it decided to work again...So I am able to query JSON again yayy~~

* Then ... the syntax for accessing JSON content (which I found in all tutorials, and worked before the JQuery bug), stopped working. Now I can have the JSON object, but can't extract its specific contents ....-> the next mysterious bug to solve

* Next steps: 1, fix the mysterious bug so that JSON elements can be accessed. 
              2, when 1 is done, remove server calls, and take out unused promises.


# February 10th to February 17th
## Kim
**ToDo**
   * Write test to see how much time might be saved by reworking recursive functions into ones using a loop. 
   * Rework accessibility calculations to only need recalculation when barrier passabilities are changed (as actions are taken)
   * Collect solution information to check whether our accessibility is too high
   * Refresh memory on the multiple-paths to node tie-breaking problem

**Report**
   * Recursive vs Loop:
      * I wrote javascript code that compares the time of looping 10,000 times to the time of recursing 10,000 times. (in milliseconds)
         * Average Time (10,000 repetitions)
            * Loop: 0.0795  
            * Recurse: 0.1040  
            * Difference: 0.0244    

   * I started updating the accessibility calculation.
      * I think it makes sense to continue this after we've decided whether it is worth it to switch our recursive functions into non-recursive ones. 
         * The idea is to have each node store the product of all the barriers' passabilities on the path to the root. This way, we can avoid recalculating accessibility when the selected parts of the network change. We would only need to recalculate when we change the actions taken at different barriers. 
         * In practice, I think adding this optimization involves tweaking our paint function. If so, this will be done differently based upon whether we keep or remove the recursion. 

   * Multiple paths to the Node:  
      * Xiaojian sent us a description of the way a tree is extracted from the not-quite-tree network. 
      * Since it would be possibly error-prone to mimic to mimic the algorithm code (especially with extracting subnetworks) we decided it would be best to have the algorithm's tree printed out directly.
      * Xiaojian sent us a file with parent children information: now we need to incorporate the structure into our code. (I'm thinking it would be better to use another python pre-processing script for this)

## Jingjing

**ToDo**
   * Learn about promises and when.js
      * http://www.infoq.com/news/2014/05/promises-javascript
      * https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise

**Report**
   * Summary (what I understood, might not be exact, but enough for the project)

     *The Promise is a 'place holder' for a future value, not known when the promise is created. We can associate handlers to an asynchronous events which will return values at some point later.
  
     *Thus, asynchronous methods return values immediately like synchronous methods: instead of a real value, it returns a promise, this promise will have a value at some point in the future, now it's like return var value="unknown, i ll tell my handlers when I am a real value".

     * kind of like event listeners, we can associate functions when promise gets back something, then do something.  promise.then(function1, function2). function1 runs when promise becomes the right value, function2 runs when promise becomes an error.

    * each promise needs two functions associated with it, one for success handling(handle the desired value), another for error handling.

	-> DIFFERENCE: events can keep happening and keep being handled, one promise only success/fail once.

        -> even when we add the "promise listener" when event already happened, the handler will still be called

* Detailed notes in my oneNote notebook, not sure where to upload keeping it there to organize

* Before promise became available in Javascript, it was available in forms of libraries like when.js. when.js basically does what was mentioned above. It has many more handling functions, like when promises ready, when any promises ready etc. The only thing that is used in bird.js is just when.then.

# February 4th to February 10th
## Kim
**ToDo**
   * Find profiling tool to use for improving site speed
      * Determine which areas of code are most time consuming
      * Work towards improving them
   * Add svg transform elements to manually control pan and zoom (instead of using Raphael)

**Report**
   * Added svg elements for zoom and pan! 
      * There are now two svg transform elements that wrap directly around the stream and node drawings
      * Zoom and Pan update the transform attribute
      * Zoom is not yet from center
      * Pan lags behind mouse movement
      * Pan and Zoom and now much faster! 
         * Some of the display is different; raphael was tweaking settings as we zoomed in and out
   * Ran Chrome profiling tool
      * Many of the top functions are Raphael
      * Copied order of NetworkExplorer functions
         * Many have a warning next to them: ForInStatement not optimized

## Jingjing
**ToDo**
  * Build Design Documentation from code

**Report**
  * Tried to debug the JQuery bug, tried a few script links. Found online there are some similar cases but their solution did not work for me. It's still undefined.
  * Created class structure documentation (functions and descriptions)
  * Created a call sequence draft (hand drawn version)
  

# November 13th to November 19th
## Kim
**ToDo**

* Only draw barrier nodes
   * Add selection and hover listener to stream segments
   * Make sure segments can produce enough information upon hover
* Experiment with modifying svg directly in order to transform
* Look into Raphael set for grouping elements, in order to add transform attribute to the set.  
* Flip river network (in json data processing)
* Fix alerts when suppressed (Firefox) 

**Report**

* Now only draw barrier nodes and the root node
  * added click and hover listener to streams
  * kept click and hover on the barrier nodes
  * added new method to format information text for streams
* Worked on alerts problem
  * added our custom alerts function
  * added browser detection
  * have not found out how to determine whether alerts are disabled
  * added variable to turn off alerts: one can set it in one place if planning to disable alerts and run in firefox. (temporary measure)

## Jingjing
**ToDo**
* Trace through the puzzle
* figure out where points are updated

**Report**

* Figured out why we only have one vector showing
  * the interpolate method returns a vector using all of the data in one input, so we get one vector
  * it uses the bunch of points, and performs inverse distance weighting, which basically produces values for unknown points on the map using knn, and by putting a weighted mean force on the known ones(through some magic complicated formula).
  * then it takes another bunch of input, and produces a new vector
  * then it fades the old particle, and drawing particle with new vector
  * since we are supplying the same fake data every time, the only vector that is produced every time is [-4.46, -9.88] which makes sense according to the dots direction we saw on the map(towards top left), the value is kind of big, that's why the points appear to be rushing to the top left corner.


* So points are used to create vectors, and one vector together with the next one are used for particle updates. They are updated "wave by wave". And points and particles are not the same thing.

* When the code requests data from server, it gets back 5 rows, so we need to feed in data in a similar way, a few rows a time according to the time difference we want, then the current calculation should still work. But still need to figure out how to feed in / replace the requesting data part of code.

# November 6th to November 12th
## Kim
**ToDo**

(expected to flood over into next week)

* Figure out why some parts of the network cannot be selected.
* Only draw barrier nodes
   * Add selection and hover listener to stream segments
   * Make sure segments can produce enough information upon hover
* Make pan move along with mouse
* Zoom from center instead of top left corner
* Check accessibility 

**Report**

1. Zoom now zooms from... not the left corner, but not center either. 
   - The problem is that while we set the width and height of our view, this isn't always the actual width and height... the ratios change. Ultimately, we need to look into exactly what is going on with Raphael and svg to determine how the display works. 

2. Pan is improved slightly, but the same problem as described under zoom applies.
3. Found the problem with selection!!! 
   - The problem is in our original data. Some nodes can be reached through multiple paths (so they have multiple parents in the original data). This means that the nodes which are reached in multiple ways can never be selected, and neither can any of their descendants. The networks starting from those nodes are always deselected when the website updates the path to the root, and deselects any other networks that branch off.
   - I switched the order of sub-network selection and path-to-root-selection/deselection of everything else (to do the selection after the path-to-root-/deselection). This is not a thorough workaround: the path the the root is no longer completely shown. We could deselect based on asking nodes if they have a given descendent, but this feels very inefficient.
   - Right now, the website sets the display to a zoomed-in view of the problem section. 

**Edit** 

Fixed the behavior of the network when there are multiple paths to nodes: I deselect the entire network, then select the path to the root, and then select the network. This does feel a bit less intelligent than the previous approach, but it does work. 

Note: both paths to the root are no marked: nodes only have one stored parent, even if there are actually multiple in the data. As a result, only the path to the root that goes through the stored parent is marked. 


## Jingjing
**ToDo**
* Continue exploring if we can draw with local data
* Try to integrate animation with a small set of test bird data

**Report**
* **Retrieving Data**
* Contacted CartoDB team: they replied that CartoDB does not interact with local data, it visualizes data that is hosted in the cloud.

* Managed to add a CartoDB layer to the basemap, but then realized that CartoDB does not really handle animation(it can blink on the spot but does not move around). Here are the problems with using CartoDB:
    * seems like getting data from CartoDB needs some sql manipulation( which I still don't understand -.- )

    * Studied the code of the euro team, they are using CartoDB just as an database, not using CartoDB libraries to draw anything.

    * CartoDB and my d3 map are using different scale and coordinates -> Needed a lot of hack and hardcoding to make them align, and zooming only works on one of them so once changed they are out of sync again. 

* Loaded and parsed geojson file directly from local directory, looks like it is ready to use. Couldn't test because of a little(big?) bug with animation.

* Two possible directions for next step regarding getting data:
      * get from cartoDB server 

            * less modification is needed on the working code of the Europe Bird project

            * but need to learn how sql works(or this is actually a good thing to learn) might take up more time.

            * need to upload all data to cartoDB in the future might be a pain.

      * get data directly by parsing local json file

            * this saves lots of work of going through the server

            * but need to modify lots of the working code / draw from scratch i.e. a lot more exploration/experimenting needed   

* **Animation**

* Got rid of the weird rectangle on top of the map, by reorganizing the html (didn't add or delete anything though which is weird)

* Trying to modify on existing animation structure of euro bird, as building from scratch might take too much time (they took code from the Japan project, and using sql to get data, I think it's more efficient to modify from end product rather than build step by step from zero.)

* Stuck on a syntax _basemap.bbox_, this syntax worked fine for the Europe project, they didn't define it anywhere looks like a built in syntax to get bounding box. But in my code it is complaining undefined. So I searched for bounding box, all online resources say that getBBox() can be called on svg element, and when I tried it throws some kind of exception and that method is ignored, which resulted in subsequent methods are all not working.

* **Next Step**
* I figured that it was not very structured to be experimenting on both animation on basemap and data retrieval at the same time. 
* So I think i better work on animate on mock bird data on my basemap as next step, once that is working, then I will be able to test whether real data retrieval is working or not.

* Need to discuss whether to go in the direction of server data or local data given the tradeoffs.

* **UPDATE** 

* Fixed the bbox bug (by hacking): walked through their github commits, and found out that at one point their topojson file suddenly got 1 more field called bbox, the numbers look like the left bottom corner lat-long of belgium and top right lat-long of Netherland. So I hard coded in bbox with lat-long of our radar region. 

* I fed the interpolate method with a set of fake data(made an array of a few rows), and now there are dots flying on our basemap!

* Intercepted the sql request and saved the data they got back, next step is to somehow make our data look like that, basically rows of the fields, come in a few rows at a time.


# October 30th to November 5th
## Kim 
**ToDo**

1. Debug the larger network!
2. Add painting optimization
3. Fix the Firefox alerts disabled bug

**Report**

Fixed the bug! It ended up being a data problem after all. The keys for the node entries weren't the same as the NodeIDs in json. While this was not actually the cause of the problem, it was a symptom. I suspect that when I tested the json data file for the nodes in my subnetwork, I thought that the missing nodes were there because there were node entries with those IDs as keys. The data formatting code was adding entries using an incorrect field as the key; it sometimes overwrote previous nodes stored using that key. 

I added the painting optimization. The big network is slow, but it isn't as slow now that it doesn't unnecessarily repaint.  


## Jingjing
**ToDo**

* Try to extract data from the topoJSON containing bird information
* Experiment with animation

**Report**
* made arrow with made up coordinates 
* made a mini animation with made up vectors
* so it is just a problem of getting bird data out
* BUT : encountered some problems trying to get the real data out of topoJSON
     * took a look at the raw topoJSON file, the geoJSON data with the fields might be lost?
     * it might be encoded like we talked about last time
     * in the Europe bird project, they used some sql stuff when dealing with the bird data, that might be what I am lacking -> need help understanding what they did to the bird data O.O
     * I have a feeling that the d3 investigation should be almost done, it is used to display the bottom layer of map & radar location, the next step involving birds data with many fields shouldn't still be about the topojson&d3, it might have something to do with the **CartonDB** library (they did something like hosting geoJSON files on CartonDB, and some sql stuff which I have not figured out how it works yet)
* weird bug: changed the code structure by separating the css html and js files, a mysterious blue rectangle appeared above the map although I did not add any html/css for that




# October 23rd to October 29th
## Kim 
**ToDo**  

1. Hopefully find the problem in the javascript code! (with the disappearing nodes and unreachable stream segments. 
2. Zoom from center, pan move with mouse (if need a break from the debugging). 

**Report**

Have a patch for the problem, but have not solved the root of the issue. In the part where connections are formed between nodes using the streams data, there are many nodes not present. The patch is creating nodes for the missing ones, with default non-barrier status. I am still investigating the absence of the nodes. 

I intend to have the patch report the IDs of the nodes that are missing. Using that, I'll double check that those node IDs are not encountered when reading in the nodes. (Since they are not in our Dictionary, they really shouldn't be read in, but it seems safest to double check that)

If the nodes indeed are not read in, I'm going to give all missing IDs to a python program that will record which ones, if any, were in the data sent over. 

The patch takes us from over 3000 nodes to 40 nodes. Thankfully, the network in the tool seems to behave with the patch! It is slow to repaint, so I intend to add a variable that tracks whether a repaint is required for each portion of the network. Since iterating very the network without painting does not take much time, this should speed things up immensely when selecting different portions of the network. It will, however, not improve matters when the entire network is selected and the accessibilities have changed. 

## Jingjing
**ToDo**

* Look into how some of the things in d3 work.
* Display map of Northeastern United States.
* Display more details on the map(states borders etc).
* Color scheme to make it look cooler. 
* Play with the csv bird data  


**Report**
* Studied the tutorials about what the d3 codes are doing/ how they work, and added information to project wiki:
           * https://github.com/rjjkathy/BirdMigrationVisualization/wiki/How-things-work          
* Integrated another geojson file with states information into the existing topojson file
* Added states border display
* Added states color changes
* Changed background color scheme
* Added major cities display

* Converted one csv data into geojson
* Added the info as dots on the map for now (plan to try to get more info from it later)

* New files committed to : 
          * https://github.com/rjjkathy/BirdMigrationVisualization


# October 16th to October 22th
## Kim
**ToDo**

1. Debug larger network! 
2. Tweak zoom and pan if manage to debug larger network/need to switch gears for break.

**Report**
 
1. Good news: found out what is happening with nodes/streams to make it so that the larger network is fragmented and disconnected from itself. 
   - Nodes present in the original data are not present in the website. 
      - This problem does not show any signs of ocurring in the subnetwork we have been working with. 
   - The children of the absent nodes are designated as roots in the site (because their parents are not there) 
   - The absent nodes are present in the original data, the slightly processed data, and the formatted json.
   - Therefore, the problem originates in the javascript code.  
2. The not awesome news: thus far, have not found the bug in NetworkExplorer. 
   - Most of my time was spent combing through the data to determine which code started the problem. 
   - I have determined that though the absent nodes are present in the json data, only one (of the subnetwork I was tracking the data for) was read into the tool.
   - When stream segments are joining the upstream and downstream nodes, they do not end up managing to do so because some are absent by this point. At least, it currently seems that way. 

# Jingjing
**ToDo** 
* Use the same procedure to produce json files for US map shape file
* Draw the US map

**Report**
* downloaded the shape data from http://www.naturalearthdata.com/downloads/50m-cultural-vectors/
* used countries shape file and populated places shape file to create two geojson files
* created topojson file from the two geojson files
* created a webpage to display the map
* files are committed to : https://github.com/rjjkathy/BirdMigrationVisualization

# October 9th to October 15th
## Kim
**ToDo**

1. Debug larger network.  
2. Update visual display of barriers to distinguish between dams and crossings. 

**Report**

I debugged the behavior of website when multiple distinct networks are present (primarily selection and deselection). I haven't finished debugging, but I have managed to determine some new information! 

Information found: 
   - In optNetwork data that the website receives, there are over 3000 roots. This seems to be a data problem. 
   - In the display of the networks for optData, there are many segments that are never colored. They are created,
but for some reason they are not reachable through the nodes and therefore are never changed (those are now shown in red). 
      - I found that there is a tiny segment in the subnetwork we've been using that has the same situation because there are two streams with the same downstream and upstream nodes, but with otherwise different data. This causes the first segment created to be overwritten, and the second one is the one linking the two nodes. 
      - This does not seem to explain all of the uncolored segments in optNetwork. 
         - Some segments seem to link two nodes that are not actually connected according to the website.
         - Sometimes segments are red at the end (the most upstream) of the path through the network, and do not
have a visible upstream node. 
         - Some segments might be uncolored because the nodes they're connected to are unreachable, though this would be unexpected in light of the fact that all nodes are correctly colored gray when unselected at the initial loaded network. Unfortunately, some nodes do not recolor when clicked. 

Ultimately, while I am not finished looking for more information about circumstances where stream segments are not reachable/colored, I have shifted to trying to examine the data. This is a challenging error to be investigating in that there has been no hint of these issues in the other network(s) we've seen. This implies that the problem does not directly lie with my JSON conversion script. It also tells us that at least sometimes, my network extraction scripts work as well. I'm looking at both my scripts and the (original) data itself in trying to find the problem. 

## Jingjing
**ToDo**
* cool website: http://earth.nullschool.net/jp/#current/wind/surface/level/orthographic=284.23,-84.84,285
* make a map

**Report**
* There is an open issue with the necessary software installation (Node.js, then topojson installation) on Windows. Tried most of the possible solutions found online it still didn't work on Windows. The error messages says it is likely to be an error with the code and sent notification to author.
* I did not have my Mac with me during break so wasn't able to create the initial json files needed
* Installation worked on my mac when I got back 
* Followed the map tutorial and reproduced the Britain map

# October 2nd to October 8th

## Kim 
**ToDo**

1. Prepare for presentation.
2. Work out kinks in website. 
   - Specific focus on debugging the larger network
3. Remove the text field inputs and possibly shift to locations of the information areas for nodes and the solution.

**Report**

1. Prepared slides for presentation, practiced presentation, and so on. This took awhile (probably more than necessary) because I'm really particular about how things look. 
2. Got the website layout to work better!
   - The two information displays (overall solution, and node hover) are now in the bottom corners of the website.
   - The budget slider no longer jumps up and down as node information comes and goes. 
   - The budget slider is not below the information areas. 
   - The length of the website no longer changes, so scrolling is not required, and the node information and budget slip off the bottom! 
3. Changed color of information text to provide more contrast--picked a color from the possible stream segment accessibility colors. 

## Jingjing
**ToDo**
* Prepare for presentation. 
* Begin working on/thinking about the radar visualization website. 


**Report**
* Added git commands sequence for solving conflicts that Dan discovered last week to the resource section, under GIT.
* Libraries & data used for bird-visualization:
     * [D3.js](http://d3js.org/). There are geospatial functions for drawing a svg basemap from a **topojson** file. (So we need our data to eventually be some topojson file.)
        * D3 on github: https://github.com/mbostock/d3
        * D3 tutorials: https://github.com/mbostock/d3/wiki/Tutorials
        * Map tutorial: http://bost.ocks.org/mike/map/ this talks about how to get map data + converting geoJSon and topoJSon.
        * Found a really pretty visualization drawn with this D3.js: http://d3.artzub.com/wbca/
        * Even found a Chinese API https://github.com/mbostock/d3/wiki/Api%E5%8F%82%E8%80%83, just noting down for fun....
     *  **[CartoDB](http://docs.cartodb.com/)** Platform: library used to retrieve data / interact with data
        * [Bird migration altitude profiles](https://lifewatch-inbo.cartodb.com/tables/bird_migration_altitude_profiles/public) and [radar locations](https://lifewatch-inbo.cartodb.com/tables/radars/public) data are hosted on CartoDB. Looks like they are **GeoJson** files, do we have those? If not we need to somehow convert existing ones into geoJSon.
        * API : http://docs.cartodb.com/cartodb-platform/cartodb-js.html#create-a-visualization-from-scratch
        * Looked through some tutorial: some initial starting sample https://github.com/CartoDB/cartodb.js/blob/develop/examples/easy.html
        * This library can integrate google map visualization, might be useful to our river graph too:
               * Visualization Example: http://cartodb.github.io/cartodb.js/examples/gmaps.html
               * Google map integration source code: https://github.com/CartoDB/cartodb.js/blob/develop/examples/gmaps.html
        * Another random cool Hobbit map done with the library:
               * Visualization : http://cartodb.github.io/cartodb.js/examples/TheHobbitLocations/
               * Source Code: https://github.com/CartoDB/cartodb.js/tree/develop/examples/TheHobbitLocations
     *  they used code from a **Tokyo wind&pollutants visualization project** on github:
        https://github.com/cambecc/air


# September 25th to October 1st

### Kim
**ToDo:**

1. Test website on another network (and a bigger one).
2. Look into ways to further reduce file size. 
   - Compressed json might work if it is supported. 
3. Add an area to the website do display budget information and to display habitat reward. 

**Report** 
  
1. Smaller data file: Some online sources suggest data serialization formats similar to JSON, while others recommend using HTTP encoding, and others seem to work to reduce the size of JSON objects. There are a lot of different opinions online, so it is possibly a little hard to say what would be best without more experience/context. It also seems as though more focus is on data being sent _from_ clients, rather than from the server, as the server might have more ability to compress files first. There is also the concern of how to _decompress_ files. 
   - JSONC: https://github.com/tcorral/JSONC   
   - Other JSON-like resources: 
        - Binary JSON: http://bsonspec.org/
        - Message Pack: http://msgpack.org/
   - HTTP: 
        - http://java.dzone.com/articles/just-drop-binary-if-youre
        - http://www.serverwatch.com/tutorials/article.php/3514866/Using-HTTP-Compression.htm

2. Added an area on the website to display overall information about the network! Currently, it displays the current budget, the current habitat, the original habitat, and the habitat gain. 
3. Bigger Network...
   - The good news: the network for which opt was generated does not take ages to load!
   - The bad news: the display does not appear to be correct. Either there are multiple disjoint networks within opt, or many stream segments are not colored properly. Selection and deselection also does not quite behave. I'm working on debugging this currently. 
        - I have added code to deselect any networks other than the one with the currently selected node. (It's only a couple of lines--it should have been added when we realized that the tool might have more than one network in it at a time)
        - I am writing a python script to load in a network and then give information about nodes when given a node id, and to print out information from multiple input sources. It seemed as though this could be helpful. 
        - I intend to color all stream segments a different color when they are created, to see if we are truly never getting to them when setting all the colors for the network (initially, and on node selection and budget change).
   - **Update: apparently there are 3967 roots. Since this is supposedly the network for with opt was generated (and it is the one from the visualizations we have) this seems incorrect. Ultimately, there may be a data problem, though the website should handle the extreme number of networks better than it does.**

### Jingjing
**ToDo:**
* Github shell commands
* bugFix: Mouse up event on another object
* bugFix: Pan zoom scaling
* Firefox issue: ○ Zoom buttons
               


**Report** 
* Git commands
      - added link to the git commands explanations to the resource page. 

* bugFix: Mouse up event on another object
      - after fixing this I realized i better not fix it, because if we drag it out of range and let go then we lose it foreverr...So it is better for it to fail to listen to mouse up event and continue to follow the mouse.

* bugFix: Pan zoom scaling
     - Added scale so that when zoomed in or out, the speed remains somewhat consistent.

     - When the scale is 1, when shifting viewbox by the amount mouse coordinates changed, seems the viewbox is moving faster than the mouse. I haven't figured out whether viewbox and mouse coordinates are using the same measurement or how they are related. 

* Firefox issue: ○ Zoom buttons
     - Spent way too much time playing with CSS..... (It is fun!)



# September 18th:  

### Kim
**ToDo:**

1. Examine inconsistency of passabilities.
   - Examine unusually high number of barriers (especially dams) in the subnetwork.
   - Extract another subnetwork for comparison. 

2. Write script to take the ID of a subnetwork node and get the original node ID.
3. Trace through the solution found by the program to verify correctness. 

**Weekly Report:**

1. Now have the same river network with very different passabilities! After a lot of combing through all of my python code I found an inconsistency with where the barrier information was coming from.  
   - As a result, some of the coloring may be off: for the first time we have some (a lot) of nodes that aren't barriers.
   - While I did not have time to comb through the found solution (the python code took a long time) I believe that the shown solution now makes much more sense: the nodes in this network that are barriers are further downstream in the network, which explains why no actions were taken at/near the root of the selected subnetwork. 
   - The new json file is on dropbox: Github seems overwhelmed by it, which is why it wasn't up before this either. Github stops responding and doesn't seem to work through the issues when it gets more time. 

2. Reduced the number of coordinates used for the stream segments. 
   - While the json file is not much smaller, once the file is loaded the page finishes its display much more quickly. 
   - (I did this before the other to-do list items because I thought the expected speed improvement would be very helpful)

3. Tested zoom and pan (on mac laptop):
   - Chrome:  
       - mousedrag to pan 
       - pinch or stretch fingers to zoom in/out
   - Safari:  
       - mousedrag to pan 
       - scroll to zoom in or out (sometimes responded to scroll and sometimes did not)
   - Firefox: 
       - mousedrag to pan 
       - cannot zoom with pinch or with scroll.
       - no longer responds to + and - keys for zoom. 
       - no longer responds to hover

4. Translation of node ID to original ID is unnecessary: the IDs of nodes and barriers are unchanged.

### Jingjing
**ToDo:**

1. Pan by mouse drag
   - add something behind river to listen
   - add listener to canvas/svg object directly

**Weekly Report:**
* Tried adding transparent picture. It definitely doesn't work, because they block each other (picture and canvas)
* Added listener directly to canvas to listen to mouse events
* Used mousedown, mousemove, and mouseup in combo to make the drag, works fine.
* There is still a tiny bug when user drag out of canvas range and mouse up, it stays in dragging mode instead of stops, because canvas is unaware of the up event.
* Implement zoom through mouse scroll for fun...(but this blocked the page scroll up and down so we only use drag the side bar to scroll down now)

# September 14th:  

### Kim
**ToDo:**

1. Help Jingjing with any resource-finding she needs/questions she has!
2. Get everything set up on GitHub, including a formalization or listing of anything ambiguous.
3. Look through the raw data files to find out what is possible to achieve from the current subnetwork; continue analyzing the data after that.
4. Prepare a test case to send to Xiaojian (provivided that this makes sense after 3)


**Weekly Report:**

1. Set-up GitHub. (code, wiki, issues)
2. Compiled resources for beginning web development. 
3. Debugged solution display!!! Found a bug in the the code that traces through the solution, and now the displayed solution has more of an effect on the network. 
4. While I traced through data and solutions, this needs to be done again now that I've found the bug in order to verify correctness.  

### Jingjing
**ToDo:**

1. Get up to speed with Javascript, HTML by going through tutorials
2. Read through the paper, specs and code of the project.
3. **Possibly** start looking into mousedrag pan. 

**Weekly Report:**

1. Completed codeSchool JavaScript courses, played around with html and js hosted on local machine.
2. Read the paper, specs and code for the project. 
3. Cloned directory locally and got the website on local machine.
4. Have not started looking into mousedrag pan yet. It goes to next week's ToDo list.





### Previous weeks should go here as new weeks are added to the top.
_Formatting and deadlines not final._
***

***

***

***

***

***