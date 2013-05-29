The code is made using appcelerator's Titanium mobilesdk v2.1.4

The code uses commonjs orgnization into modules

most of the code is either in helpers, of ui

the application loads app.js which calls in turn

* ui/common/globals.js (this hold system wide global variables)
* ui/ios/ApplicationWindow.js (this holds the code for ios (ipad)) to set up the main window
* ui/ios/SearchWindow.js (this is the main containe for the entire gui)

<pre>
root
--> tabgroup (set up in ui/ios/ApplicationWindow.js and then transferred to ui/common/globals.js so it is available throught out the app)
--> --> tabs (only one tab is defined.  tab[0] holds the gui)
--> --> --> tab[0]
--> --> --> --> window (this is the main search window)
</pre>

![](images/app layout - main structure.jpg)

![](images/app layout - main structure.jpg)
![](images/app structure - homepage.jpg)
![](images/app structure - item display - connect.jpg)
![](images/app structure - item display.jpg)
![](images/app structure - search results.jpg)

<h2>Search Window </h2>
<pre>
eleements
self :: window (full screen window)
topview :: view (40 pixel header)
mainview :: view (where all the scrolling happens)
mainview2 :: view
mainviewL :: view (filter comes in from left)
mainviewR :: view (filter comes in from right)
tabL :: table (in the left mainview)
tabR :: table (in the right mainview)

subviewWrapperR :: scrollview (in mainview R - a scrollign window to hold the filter)
subviewR :: view  (within subviewWrapperR)
bb1 :: tabbedBar
bb1help :: buttonbar
bbb1 :: button
topbar :: toolbar
search :: textfield



functions
setPage
getpage
add_spinner
refreshleftlist
refreshleftlist2
mainviewR_close
mainviewR_open
addSearchTerm
tabRclickHandler
tabRclick
breadcrum_description
refreshplaces
refreshplaces2
click
bbselect_help
bbselect
search2
callsearchfromotherplace
redisplaySearchSetup
working
done
redisplaySearch2
redisplayPersonal2
displayhelp
close_displaySearchForce
displaySearchForce
addFeaturedArticles
show_correct_navigation_arrows
hide_correct_navigation_arrows
navigation_arrow_right
navigation_arrow_left


</pre>