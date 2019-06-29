## June 29, 2019
Display game phase. Calculate and display total of all routes run.

## June 29, 2019
Mark railroads as removed from the game, such as is done when playing with less than 5 players.

## June 21, 2019
Ensure every route counts at least 1 city containing its station. Ensure a route which receives the E2W bonus includes both terminal cities.

## June 20, 2019
Draw calculated routes on the map.

## June 19, 2019
Turn the calculate modal into a tab.

## June 16, 2019
Condense the entire app onto one page. Map on the left 2/3(ish) of the screen, the railroads table and private companies table (in tabs) on the right.

## June 1, 2019
Display independent railroads in the tile modal. Hide the delete button in the tile modal for stations which replace independent railroads.

## June 1, 2019
Improve connection between the private company table and railroads table.

## May 27, 2019
Display stations in the tile selection modal (as its own tab) when a city tile is selected.

## May 22, 2019
When opening the tile selector modal, if the space contains a tile, highlight it and its orientation.

## May 21, 2019
Constrain tile selector modal content area.

## April 28, 2019
Display city names along with coordinate everywhere I used to only display coordinate.

## April 27, 2019
Added visited cities and their values to the calculated route modal

## February 21, 2019
Fixed 2 minor route bugs: C5 -> D5 and railroads with no routes.

## February 21, 2019
Support independent railroads (Michigan Southern and Big 4).

## February 18, 2019
Remove phantom tiles which caused incorrect routes.

## February 18, 2019
Correct Report Issue button.

## February 15, 2019
Fix validation typo which was leading to sub-optimal route selection

## February 14, 2019
Display stations on the map

## February 11, 2019
Automatically place a station on each railroad's home city.

## February 9, 2019
Ignore private companies in phase 4, except for Mail Contract.

## February 9, 2019
Redesigned the private companies table to align its style with the railroads table.

## February 9, 2019
Added an About tab.

## February 2, 2019
Prevent deletion of private company names. At page load, always restore private company names.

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
Improved error surfacing. Hooked up debug level logging and related controls.

Deployed routes-1846 0.4.2. Allows debug log collection and control.

## December 5, 2018
Allow calculation when no tiles have been placed.

## December 4, 2018
Deployed routes-1846 0.4.1. Corrected mail contract to only apply to one railroad.

## December 4, 2018
Deployed routes-1846 0.4. Adjust route calculation algorithm to run across multiple processes, resulting in huge performance gains (in terms of time to run).

## November 27, 2018
Split the calculation work to another worker process. Creates a work queue using python-rq.

## November 27, 2018
Deployed routes-1846 0.3. Improved the algorithm in both speed and memory consumption.

## November 22, 2018
Add private companies (Mail Contract, Meat Packing Company, Steamboat Company). That I missed them before publication was _bad_...

Deployed routes-1846 0.2. Supported using private companies for route value calculations.

## November 17, 2018
Handle tile table updates better. Disallow duplicates and ensure only legal coordinates.

## November 16, 2018
Added tile entry via a map. You can now click on a space on an image of the board, which will bring up a modal to choose the tile to place. It will show up as you selected. 

## November 13, 2018
Deployed routes-1846 0.1.2. Fixed issue placing a station on Chicago.

## October 31, 2018
Launched!