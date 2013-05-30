![](images/app architecture.jpg)

The code is made using appcelerator's Titanium mobilesdk v2.1.4 (http://www.appcelerator.com/platform/titanium-studio/)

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

