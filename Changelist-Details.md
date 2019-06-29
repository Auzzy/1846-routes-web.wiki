## June 29, 2019
### Display game phase. Calculate and display total of all routes run.
Displaying the game phase was requested a while ago, and with calculate no longer a modal, it felt like I finally had a natural place to show it. The total of routes is a convenience piece that should have been done a while ago, but it kept being deemed less important than other tasks. But it was easy to bundle it with displaying the phase.

## June 29, 2019
### Mark railroads as removed from the game.
At the same time as I encountered the route rule error, I noticed I'd actually been playing wrong. I'd been treating removed railroads the same as those which hadn't be opened yet; their home cities passable. As such, this app treated them the same (incorrect) way.

Correcting the algorithm was pretty simple. It just meant railroads marked as removed should be treated as railroads with no trains and a station at their home city. This means they can't run routes, but having a station on their home city blocks that path. A couple other checks prevent them from owning private companies or placing other stations.

Fixing it in the app was focused on how to make it most user-friendly, especially the import modal. I settled on a special value to mark them removed in the railroad import/export tab in order to prevent the user from having to paste an extra time. It also keeps the modal from getting too cluttered with an extra tab.

## June 21, 2019
### Route rule fixes
Reading through the rulebook, I noticed a rule I'd missed. Not only must each path contain a railroad's station, it must _count_ that station. As I've been playing wrong in the real world, I also missed that rule for this app.

The fix wasn't too tricky. It was just a matter of finding the highest value station city on the route and always forcing its selection.

Correcting this revealed a new potential bug. Previously, since the highest value cities were always chosen, it would be impossible to get an E2W bonus that didn't count both terminal cities. But solving the above problem meant this was no longer true.

Luckily, its fix was very similar to the other fix. In fact, they use the same codepaths, just with different inputs.

## June 20, 2019
### Draw calculated routes on the map.
This has been a long time coming. Ever since realizing that if you rely on the app, then you're probably not sure of which routes you've been running, and so it makes it harder to know which tiles to upgrade later in the game. Additionally, you can see some of the odd routes that emerge in such a complex network, which are harder to visualize if you're just drawing it in your head.

I'm super happy with this update. It's definitely my favorite update thus far, as I think it's one of the most useful.

## June 19, 2019
### Turn the calculate modal into a tab.
Once I added the map, I quickly can to dislike how the calculate modal obscured it. So once I set on the railroad and private company tables becoming tabs, it was very natural to morph the calculate modal into a tab.

...well, a pseudo tab. I didn't want the routes to remain visible after the game state changed. And as the tab would show nothing until a calculation was taking place, it felt awkward for it to be a proper tab you could visit. Additionally, making it a button which showed a tab panel allowed for the user to select the railroad they wanted to calculate with one less click.

## June 16, 2019
### Condense the entire app onto one page.
I've intended to make this change for months, and started playing around with it a while ago. I wasn't happy with the result until recently, until I hit on the idea of putting the private companies and railroads into tabs.

During play, this is much easier to manage. No need to constantly flip back and forth between tabs, either to input info or to just view it all at once. And you can see the railroad info and map at the same time. It's also handy to only need to open a single modal to import the whole game state.

This change also prepares for the next couple changes I've been looking at. First up is removing the calculate modal in favor of displaying it next to the map, so you can see the route after calculating it. That change will in turn enable the crown jewel, and one of the most important updates: displaying the calculated routes on the map.

## June 1, 2019
### Display independent railroads in the tile modal. Hide the delete button for stations replacing independent railroads.
A couple UX improvements surrounding independent railroads in the tile selection modal. Added some logic to display independent railroads, when appropriate. Also hides the delete button for any station which replaced an independent railroad on acquisition. While the delete button didn't do anything in this situation, removing it reduces confusion.

## June 1, 2019
### Improve connection between the private company table and railroads table.
The first fix was a bug which allowed users to remove a station placed by acquiring an independent railroad. To do so, whenever the station list is changed, I ensure a station exists for each independent railroad it owns.

The other removes all private companies owned by a railroad when that railroad is removed. This means no more phantom owned companies, greatly reducing strange situations.

## May 27, 2019
### Display stations in the tile selection modal (as its own tab) when a city tile is selected.
Turns the tile selection modal into a tabbed interface, although the stations tab is only shown for city tiles. A city tile will display each station's railroad name and token. You can add stations with the dropdown at the bottom of the list. Stations can be removed with the delete button. If a station doesn't have a delete button, it's either the railroad's home city, or a station that replaced an independent railroad upon acquisition.

For Chicago, things are slightly different owing to its separate branches. Each branch is listed with its neighboring coordinate, and each one has its own addition dropdown.

Centralia is also a special case. It is the only city tile which cannot be upgraded, but isn't a home city. As such, it can now open the tile selection modal, but only the stations tab is displayed.

I elected to ignore tile capacity when adding stations. This is true for all methods of adding stations, and allows for easily changing tiles, regardless of station count. Maybe at some point I'll respect tile capacity when adding stations, but it's not super high priority.

## May 22, 2019
### In the tile selection modal, display selected tile
If you select a space with a tile, it makes sense for the tile selection modal to select that tile for you. This is especially useful if you placed the right tile in the wrong orientation. I also had the modal scroll when opened such that the pre-selected tiles start on screen.

## May 21, 2019
### Constrain tile selector modal content area.
Previously, the entire modal fit on the screen, and the content was scrollable. But some change caused the modal to be as long as the content. This meant the cancel and report issue boxes were off screen, and it caused the code which keeps the orientation selections on screen to break.

I'm not certain what caused this bug. Even if I roll back many commits, it still happens. This leads me to believe there's been either change to Bootstrap (I link their libraries via their CDN), or a change in how the major browsers (i.e. Chrome and Firefox) interpret height by percentage.

The solution ended up being simple: setting the height of the entire modal, instead of the height of the content section.

## April 28, 2019
### Display city names
I've been intending to do this since the beginning. Everywhere I used to only display coordinates, now I display both. This includes the tile selection modal, the railroads and private companies tables, the stations modal, and the private company dropdowns. I tweaked some of the spacing, too, in the hopes of it not feeling too busy.

## April 27, 2019
### Visited cities and their values
This was requested, and also just makes sense.

One of the unfortunate parts of this app is the lack of visualization of your routes. This becomes especially problematic later in the game, when you're looking for the most beneficial tile upgrade. The ultimate solution will be to draw the route on the map (eventually). But also useful is calling out which cities from the route were actually visited, and their value for this run. This lets you make decisions based on which cities pop up most.

I figure not everyone wants this, and it does make the modal larger, so you also have the option to turn it off. And that setting is sticky, so you don't have to toggle it every time.

## February 21, 2019
### Fixed 2 minor route bugs
These are rare and not the most consequential, as you're unlikely to need the app at this point in the game.

One fix displays a user-friendly message when the railroad has no legal routes. Previously, it was an incomprehensible error message. The other fix allows a railroad to run the route C5 to D6 (Chicago Connections to Chicago). It's unlikely to be your best route, as you'd need to be into phase 2 by that point, but it's definitely possible.

## February 21, 2019
### Support independent railroads
Somehow, it took me this long to realize I needed to support the independent railroads. Okay, it was really almost 2 weeks ago, but still.

In any case, they're in now. When no owner is selected, they're placed on the map, and treated like regular stations. If an owner is chosen, that railroad is given a station at the appropriate coordinate, and the independent railroad token is removed. If it's phase 3 or 4 and no owner has been indicated, the token is also removed, as per the rules.

## February 18, 2019
### Remove phantom tiles which caused incorrect routes.
This was a twisty one.

There was a bug updating tiles which could cause them to appear twice in the table underlying the map. Since the table is drawn sequentially, and the duplicate entries were appended to the table, the map would always look correct. And the library used for route calculation has the ability to handle these duplicates seamlessly, as long as they represent legal upgrades. Additionally, this didn't always happen - only when the tile was first in the table. So a bunch of things hid the problem.

The cause was making use of false-y JavaScript values, and forgetting that 0 is false-y. When looking for the tile to overwrite, the code returns the row number to edit. But if it was 0, it went down the same branch as null, and added a new row. That has now been corrected.

## February 18, 2019
### Correct Report Issue button.
There was a typo in a function name for gathering information from the redesigned private company table, which caused report submission to fail.

## February 15, 2019
### Fix validation typo which was leading to sub-optimal route selection
While working on a new feature, I noticed one of my test routes wasn't giving consistent results. More than half the time it was right, but occasionally it was wrong. And while it was usually by $10 or $20, it was sometimes more.

Some hunting through debug logs showed the best route was sometimes being filtered out, due to a typo. In the validation loop (which solved a lot of my Chicago problems), each route is subjected to some tests. If it fails one, the loop continues to the next route; if it passes them all, it's added to a list to be returned as vetted. In one instance, I was breaking instead of continuing; a holdover from an earlier version of the code. This was terminating the validation loop early, leading to some routes being left out of the vetted list. Since the data structure in question was a set, the iteration order is based on Python's hashing and iteration implementations, hence it not being deterministic which routes were omitted (from a user perspective).

## February 14, 2019
### Display stations on the map
Eventually, I'd love for all interactions to be done through the map (or at least, the map page). This is a step in that direction, as it represents the first time I propagate info from the railroads page to the map page.

Note that although stations won't overlap normally, if you add more stations than a tile can hold, they will; I've made a conscious decision to not prevent that in the app. This avoids restricting the order in which you build the map, which can be useful for restoring a game, or just messing around with the app. Once you go to calculate, however, if you have a space with more stations than it can hold, you will get an error message.

I also decided to modify the map to remove all icons on it. This is to avoid confusion between placed tokens and an unfounded railroad's home city. Removing the reserved spaces was just for uniformity.

You'll note I currently don't display the meat packing or seaport tokens. Those will come later, at the same time as the Independent Railroads (once I add them...).

## February 11, 2019
### Automatically place a station on each railroad's home city.
This is another measure meant to make your life easier by not forcing you to think about rules. Or not some much a rule as much as...just a thing that's true? You know what I mean. Since it just happens when a railroad is founded, my app should do the same. In that vein, the app prevents you from removing it in any way, and will put it back if you do (e.g. through the import modal). And even if you succeed somehow, the underlying library code knows the railroad's home cities, and will add it back in.

This change was required before displaying stations because I didn't want there to be any confusion between the home city icons and the placed stations.

## February 9, 2019
### Ignore private companies in phase 4, except for Mail Contract.
During phase 4, all private company tokens are removed. As such, the app should ignore them if they're present, so the user doesn't have to remove them manually.

## February 9, 2019
### Redesigned the private companies table to align its style with the railroads table.
Followed the same process I did for the railroads table, although in some ways it's more like the map's back-end. It has some more conditional aspects like the map (can't select a token coordinate until you select an owner), but uses a number of patterns from the railroads table.

The import/export modal likely won't see much use, but as it shares the same logic as loading from local storage, it was a cheap add.

## February 9, 2019
### Added an About tab.
Contains some info about the app, as well as its features, how to use the keyboard, and how to contact me.

## February 2, 2019
### Prevent deletion of private company names. At page load, always restore private company names.
It would seem I forgot to prevent deletion of the private company names. I'd thought it was enough to set the editor to false. But that didn't handle the delete key. And saving the entire table in local storage compounds the problem, since they weren't automatically restored.

Now, any changes to the name column will be ignored, no matter what causes them. Additionally, upon page load, the private company names are written to those cells. This handles anyone who deleted them before now, and if another way is found in the future (before I can redesign the table).

## January 29, 2019
### Fixed issues with tile placement not working after the previous update.
After getting everything working, I refactored some code. And then deployed without testing that refactor. ><

I'd forgotten to add a new row to the board representation when needed, so new tiles couldn't be placed. Additionally, I forgot to actual store the map ever, so none of the changes were being saved.

## January 28, 2019
### Replaced tiles table with import/export modal on the map. Made map keyboard friendly.
This redesign was in my head after the success of the railroads table redesign. But it became a priority with the issues deploying local storage and the clear map button.

Initially, I was only going to overhaul the table, just like the railroads tab. But it quickly became clear the only difference would be how the user selected the cell. So rather than duplicate the work and/or interface, I decided to just add an import/export modal to the map, just like the railroads tab. It works the same way, too, just with different columns.

The map is now backed by an array in memory, since the previous board state tracker was the tile table.

I also wanted to ensure those who wanted/needed to interact with the app using the keyboard could still enter tiles. So I introduced keyboard controls to the map. You can cycle through all the tiles using Tab and Shift+Tab. Or you can move around the map using the WASD keys (W is up, A is left, S is down, D is right). The tile currently in focus is highlighted, and hitting enter will bring up the tile selection modal. This modal was also updated to support keyboard interaction through the Tab button, and Ctrl+Enter to save or Escape to cancel.

## January 20, 2019
### Loosen calculation restrictions. Fixed bug with removing trains and stations.
You should be able to add a railroad without specifying its stations or trains. Those are only required once the railroad is to run routes. As such, it shouldn't block other railroads from being calculated. And now it doesn't!

There was also an issue where if no trains or stations were selected in the modal, then saving wouldn't do anything. That includes removing previous trains and stations. Which was clearly wrong.

## January 20, 2019
### Deployed routes-1846 0.11.
I'd missed explicitly outlawing east to east routes. I think that, like private companies, I'd intended to implement this rule before publishing, and forgot.

## January 20, 2019
### Reapplied the local game storage and clear map buttons.
Interacting with the array backing the table worked perfectly.

## January 19, 2019
### Reverted the previous change due to inconsistent behavior.
Ugh. When applying the previous change, I'd wanted to interact with the Handsontable properly. That is, through its API. It seemed like a good way to sync up the map and table. But due to the event-driven nature of Handsontable, as well as some calls that don't work as advertised, it just caused problems instead.

I couldn't confirm what the issue was, but it seemed to stem from my used of the loadData() call. Whatever it was, I decided the best path forward was to nuke it and start the changes from scratch.

## January 17, 2019
### Automatically store the game state. Added a clear map button.
I always wanted to allow users to save their game state. It's a good defense against issues that force a refresh, and just in general a useful safeguard. Using the browser's local storage was a super simple way to do that, and turned out to be easier than anticipated.

Correspondingly, if I'm going to save the board state, there needs to be a way to quickly clear the map for the next game.

## January 13, 2019
### Redesigned the railroads tab.
The Handsontable on the railroads tab had been giving me a _lot_ of problems. Pasting, having to split up the trains, a bunch of problems with the stations dropdown, and more. It was a pain.

I replaced it with a table augmented with JavaScript. It maintains all the same features as the Handsontable, but is more reliable, is completely keyboard friendly (navigate using Tab), and includes a CSV-like import/export modal.

## January 13, 2019
### Deployed routes-1846 0.10.1.
I had been trying to catch a Chicago corner case using too simple a method. If a path includes Chicago, Chicago Connections, and another tile, the tile after Chicago must be reachable. Pretty straightforward. But because I was trying to do this by only looking at 2 tiles (since that's enough for other cities), it didn't work. So if you had a station on the D8 Chicago space, and there was a path through C7 down to D8, but no path from Chicago to D8, it would treat it as a valid path.

The solution was to look at the 3 tiles starting with Chicago Connections all at once.

## January 12, 2019
### Deployed routes-1846 0.10.
From a user perspective, this fixed 2 Chicago route issues. One arose from failing to override a method for Chicago which helped determine when a route was allowed to pass through a city. The other was introduced in an earlier attempt to fix this same issue.

These Chicago issues lead me to add a route filter to the end of route finding. All discovered routes are run through a single function, whose whole goal is to look for illegal routes which are easiest to detect on whole routes. This is in contrast to previously, when they were scattered across different parts of the algorithm, which lead to them not always being executed.

## December 29, 2018
### Deploy routes-1846 0.8.
If Chicago is the only station on a railroad's route, you must check that the route uses the proper path to/through Chicago. I think I used to catch this elsewhere, but it slipped through after some refactor. In any case, this version explicitly makes that check.

But why isn't this 0.7? I had initially thought I solved a bug, so I created 0.7. Then, when testing it in the web app, I found I was wrong, so I deleted it. But once you submit a release under a certain number, PyPI refuses to post another bundle at the same version. Hence jumping to 0.8.

## December 26, 2018
### Improve tile selection modal
I'd been intending to make these little improvements for a while. None of them were crucial, but all of them improved the user experience. They reducing the number of clicks required, as well as the amount of scrolling.

## December 26, 2018
### Add "Report Issue" button
I figure it's a lot easier to report problems when you just need to click a button in the same place you experienced the issue. Additionally, using that button automatically sends me the game state: the board, railroads, private companies, and some other info based on context (like calculate modal content). Providing your email isn't necessary, but allows me to directly contact you about the issue, either to collect more info, or let you know when it's fixed.

## December 16, 2018
### Disallow placing tiles which run into the side of terminal cities or built-in phase 4 tiles. Deployed routes-1846 0.6.
I actually didn't know this rule. Someone pointed out the terminal city portion, so I looked it up, and also saw the built-in phase 4 tile part. Oops!

The fix in routes-1846 added the check for these invalid placements to its board validation.

## December 16, 2018
### Deploy routes-1846 0.5.
There are only 2 built-in track spaces on the board (A15 and C7), making them easy to overlook. The code behind them had not been updated from an earlier version, so the method of determining the paths in an out of them was wrong.

## December 9, 2018
### Improve reliability and accuracy of the tiles displayed on the map by painting them when the tab is loaded.
Sometimes, the map was missing tiles that were present in the table. Rather than drawing the map when the tile was added to the table, which was subject to a race condition, switched to drawing the whole map when the tab was shown. That way, it always reflected the contents of the table.

## December 8, 2018
### Deployed routes-1846 0.4.3.
Implemented the method determining which Chicago station the user owned, which was present on the upgraded version, but not the built-in one.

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