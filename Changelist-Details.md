## January 29, 2019
Fixed issues with tile placement not working after the previous update.

## January 28, 2019
Removed tile table tab in favor of an import/export modal on the map. Made map keyboard friendly.

## January 20, 2019
Allow calculation as long as at least one railroad is ready. Fixed bug to allow all of a railroad's trains and stations to be removed.

## January 20, 2019
Deployed routes-1846 0.11. Outlawed east to east routes.

## January 20, 2019
After fixing the previous problems, reapplied the local storage and clear button changes. The issue seems to have come from interacting with the Handsontable via its API (as opposed to the underlying array), especially the loadData method.

## January 19, 2019
Reverted the previous change due to inconsistent behavior. Tiels wouldn't always be placed or saved, and the tile table was getting in a weird/invalid state.

## January 17, 2019
Automatically store the board state, railroads, and private companies locally in the browser. Added a clear map button.

## January 13, 2019
Redesigned the railroads tab. Removed Handsontable in favor of a custom solution. Condensed the train columns into one which handles duplicates and train limits; pops train and station selection into a modal; adds import/export modal using CSV-like syntax; and implemented full keyboard support.

## January 13, 2019
Deployed routes-1846 0.10.1. Tweaked the Chicago exit station validation to eliminate confusion when there is a tile at D8, and a station on the Chicago D8 space, but no connection between them.

## January 12, 2019
Deployed routes-1846 0.10. Corrects passability calculation on Chicago. Established route filtering as a separate step, run post route generation. Ensures routes: contain 2+ cities; contains 1+ of your stations; use a legal Chicago station (wither yours or unclaimed).

## December 29, 2018
Deploy routes-1846 0.8 (there is no v0.7). After route generation, drops any route which doesn't contain at least one station.

## December 26, 2018
Improve tile selection modal: place tile on clicking orientation; make orientation list follow modal viewport; reset scroll when the modal is closed.

## December 26, 2018
Add "Report Issue" button to the tile selection modal, the calculate modal, and the overall app.

## December 16, 2018
Disallow placing tiles which run into the side of terminal cities or built-in phase 4 tiles.

Deployed routes-1846 0.6. Adds the above check to board verification.

## December 16, 2018
Deploy routes-1846 0.5. Fix bug which prevented the built-in track tiles (A15 and C7) from being part of paths.

## December 9, 2018
Improve reliability and accuracy of the tiles displayed on the map by painting them when the tab is loaded.

## December 8, 2018
Deployed routes-1846 0.4.3. Fixed issue with route finding from Chicago when it has yet to be upgraded.

## December 7, 2018
### Improved error surfacing. Hooked up debug level logging and related controls. Deployed routes-1846 0.4.2.
Display errors from the calculation (i.e. the worker) in the calculation modal. Also adds logging hooks, both to the web app and the routes-1846 library, and the ability to control their logging levels via separate environment variables.

## December 5, 2018
### Allow calculation when no tiles have been placed.
On the board with no tiles placed, there are some valid routes. For example, Eerie to Buffalo. So calculate should not wait for at least one tile to be placed.

## December 4, 2018
### Deployed routes-1846 0.4.1.
I'd screwed up preventing the mail contract from being used multiple times. This fixed that.

## December 4, 2018
### Deployed routes-1846 0.4.
Another major algorithm improvement: parallelizing it.

Each worker gets a copy of all of routes, except the routes associated with the biggest train. Those are sorted and chunked, then passed to the workers. Then, the normal algorithm is run, with one important difference: tracking the best route in shared memory. This allows us to retain the benefits of short-circuiting despite the processes otherwise being unable to communicate.

This resulted in _huge_ speed gains. In the most dramatic example, a train set (4 4/6 trains, so not game legal) which had taken over an hour to run was reduced to about a minute. All game legal states I've seen have take under 45 seconds, with the vast majority under 30 seconds, and the average about 15 seconds.

## November 27, 2018
### Split the calculation work to another worker process. Creates a work queue using python-rq.
As I'm new to web-app development, I hadn't thought about how a server request which takes a while to response could cause problems. Heroku has a 30 second request timeout, which calculations were likely to hit, especially once you started hitting phase 3 and 4.

I used python-rq to create Redis-backed request queues, and a separate worker process to process them. I then devised a scheme to poll every second or so for the result from the server until it's done.

## November 27, 2018
### Deployed routes-1846 0.3.
The first major algorithm improvement. I found that for some board states and train sets, the calculation was hitting Heroku's memory limit and getting killed. So at the very least, I needed to address memory consumption, and ideally I'd also improve running time.

My solution involved a couple pieces. I sorted the trains and routes, then kept track of the value of each combination. This allowed me to short-circuit: by starting with the best individual route for each train and iterating, I knew if any routes after this could possibly produce a higher value for the entire set.

This reduced memory consumption _well_ below Heroku's limits. It also greatly improved running time in many cases.

## November 22, 2018
### Add private companies (Mail Contract, Meat Packing Company, Steamboat Company). Deployed routes-1846 0.2.
These were surprisingly easy to add. Meat Packing and Steamboat were easy to treat like special stations, and mail contract could easily be added at the end of route calculation (after generating route sets, but before picking one, since it can theoretically change the correct selection).

I left them off initially for simplicity, and intended to add them before public release. And then forgot. ><

## November 17, 2018
### Handle tile table updates better. Disallow duplicates and ensure only legal coordinates.
Initially, the plan was to allow duplicate rows so people could just add a new row when then added a new tile, instead of finding the appropriate row and changing it. But with the addition of the map, it became a _lot_ easier to only allow a single entry per coordinate.

The also improved the reliability of pasting. Handsontable assumes pasting into each cell is independent, but that's not true here: the coordinate impacts which tiles are available, and which tile is chosen impacts the legal orientations. To handle this, we batch processing by row, instead of just by cell.

## November 16, 2018
### Added tile entry via a map. You can now click on a space on an image of the board, which will bring up a modal to choose the tile to place. It will show up as you selected.
Nothing too much to say here. The board image comes from GMT. I cut off most of the unnecessary parts of the board, save for a buffer. Clicks are turned into coordinates based on the position of the click and the buffer around the tiles, then checked to see if they're legal board spaces.

## November 13, 2018
### Deployed routes-1846 0.1.2.
Due to some refactoring, I'd screwed up invoking the call that actually added a station to Chicago, resulting in the error message reported by a few users.

## October 31, 2018
Launched!