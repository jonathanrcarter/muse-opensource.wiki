#MUSE open source / Europeana Fork

![](wiki/images/app structure - layout.jpg)

This is the documentaton WIKI for the the Muse (Museum in your pocket) Open Source iPAD APP as tailored for Europeana to make the Europeana Open Culture APP which is available in the Apple APP store

The app consists of a source code in Appcelerator Titanium using sdk 2.1.4 and a server component which connects to the Europeana API and gathers content.

There is also a database structure used to store user generated content and feedback.

The Muse Open Source Application code was programmed by Glimworm IT BV and is available as an open source platform.  This Wiki describes a fork of this code which was adapted for use by Europeana by Glimworm IT BV.

The documentaion consists of the following

##Introduction to the app
* [Application architecture] (wiki/Application-architecture)
* [JSON data format used to drive the app content] (wiki/JSON-data-format-used-to-drive-the-app-content)

##The server side script
* [Server-side-php-script](wiki/Server-side-php-script)

##The source code of the app
* [App homepage] (wiki/App-homepage)
* [App item display screen] (wiki/App-item-display-screen)
* [App searchscreen] (wiki/App-searchscreen)
* [App featured items (on the homepage)] (wiki/App-featured-items-%28on-the-homepage%29)

##To use the code

### In order to use the project:

* download the code and import to an Appcelerator Titanium project using Titanium Studio.
* put the _server/phpserver code on your own webserver space
* create the database structure (in the eu.php), and edit eu.php with your database password and your europeana api key
* alter the resources/etc/config file with the address of the server
* alter resource/common/css with colour changes
* alter tiapp.xml with a new application id
* run the project

#### prerequisits

* titanium studio (free)
* server with php / mysql (free)
* 4 x titanium components which are all free (you can remove the flurry code if you don't have or want a flurry account):
<pre>
        module platform="iphone" version="1.1">dk.napp.social
        module platform="iphone" version="1.0">de.marcelpociot.twitter
        module platform="iphone" version="1.1.1">com.onecowstanding.flurry
        module platform="android" version="1.1.1">com.onecowstanding.flurry
</pre>