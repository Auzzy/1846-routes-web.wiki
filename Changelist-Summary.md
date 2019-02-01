I wanted to catalog the changes I make to the app, and some place to explain my thinking. I don't think it fits on the web app page itself, nor do I think it deserves its own site.

I'll maintain 2 lists. One will just be the top line summary, for those who only wanna know _what_ was changed. The other will be more detail as to why, and what I was hoping to gain.

Changes are by date released, from newest to oldest, and ending at the initial (public) release of the site.

## January 28, 2019
Removed tile table tab. Added map import/export. Made map keyboard friendly.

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