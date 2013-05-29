![](images/app structure - item display.jpg)

The item display screen is generated in the PlayWindow.js code.  The function is sent the identifier of the item and the full details are retrieved from the data source.

There are 3 parts to the display.  The image to the left which is a scrolling view with and image view inside.  The meta data display which is a tableview with a series of rows which are all data driven.  and the share an connect buttons to the bottom left.

The data is always requested when the screen is displayed.  In the case of europeana it comes from `http://europeanaapp.glimworm.com/europeana/eu.php?action=json-get&identifier= ` .  Once retrieved the function displays the relevant data and sets upa function called `updateLinks` which can be called again after a connect window has been completed.  This function is needed because if the user adds a new connection the display of links needs to be refreshed.

The connect window is launched using the function `addlink()` and displays a webview disquised as a browser with a button bar at the top.  The same function is used when displaying exiting links from the list of existing connections.

The data also contains item specific facebook and twitter images and texts.  It also contains the search terms to be used in the connect window.  almost everything is data configurable.

<pre>
There is a loop which displays the meta data around line 955 in the file is starts like this

	for (var i=0; i<ExtraMeta.length; i++){
		var button = ExtraMeta[i];
		...
	}


if you look in the code there are several custom types of line such as the one stat starts with te character § which indicates that the following item is in the europeana character set which contains logos.  this is used for the creative commons logos.  Also the one that starts with con: indicates that this is the data item used for the connect search and displays a small logo next to the label.

</pre>

Breaskdown of the connect screen

![](images/app structure - item display - connect.jpg)


The data coming from the json feed is mapped as follows :

Mapping of data onto the main display screen

![](images/screenshots and data explanation - the item page - main display items.jpg)

Mapping of data onto the meta data display to the right of the main item

![](images/screenshots and data explanation - the item page - meta and links.jpg)

Mapping of the Data onto the connect popup window

![](images/screenshots and data explanation - the item page - connect buttons.jpg)

Mapping of data onto the facebook share function

![](images/screenshots and data explanation - the item page - facebook fields.jpg)

Mapping of data onto the twitter share function

![](images/screenshots and data explanation - the item page - twitter fields.jpg)