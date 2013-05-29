![](images/app structure - homepage.jpg)

The application homepage is created with the function

<pre>
SearchWindow.js :: displaySearchForce()

- closes the filter view
- creates a window with a top of 40px (so that is does not cover the topbar)
- creates the display and adds these to the window
- opens the window (which actually appears as a layer above the search screen)

</pre>

When the search is performed it calls an internal function
<pre>
SearchWindow.js :: displaySearchForce() :: perform_search()

- saves the value of the search string in a local storage variable called 'search-string'
- resets the other search criteris in their respectie local storage variables :
	require("/helpers/LocalStorage").setString("search-string",xsearch.value);
	require("/helpers/LocalStorage").setString("yr-string","");
	require("/helpers/LocalStorage").setString("place-string","");
	require("/helpers/LocalStorage").setString("page","0");
	require("/helpers/LocalStorage").setString("type-string","");
	require("/helpers/LocalStorage").setString("query-string","");

</pre>

which is setup on the applicition lisener `asfasdfsadf`