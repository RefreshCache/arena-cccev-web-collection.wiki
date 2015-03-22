# Search Connector[&para;](#Search-Connector)

The Search Connector modules are a set of modules that work together but mostly all it really does is talk with a Microsoft Search Server - passing whatever you type into a search textbox to the Search Server’s web service and then displays the webserver’s response/results in a table grid.

The code for these files is in the repository under the Cccev folder: [http://redmine.refreshcache.com/projects/cccev-web-collection/repository/show/trunk/Arena/UserControls/Custom/Cccev](http://redmine.refreshcache.com/projects/cccev-web-collection/repository/show/trunk/Arena/UserControls/Custom/Cccev)

## First Things First[&para;](#First-Things-First)

Before you do anything, you need a Microsoft Search Server running _and crawling your site_.  Our module does nothing unless you get that up and running first.

Once you've got that working you can proceed...

## Dependencies[&para;](#Dependencies)

The search connector module uses some stuff inside our WebUtils library.  You can [download Arena.Custom.Cccev.WebUtils.dll](http://redmine.refreshcache.com/attachments/download/198/Arena.Custom.Cccev.WebUtils.dll?title=Web+utility+class+that+contains+our+search+library "Web+utility+class+that+contains+our+search+library") from the files section: [http://redmine.refreshcache.com/projects/cccev-web-collection/files](http://redmine.refreshcache.com/projects/cccev-web-collection/files)  Drop it into your Arena/bin folder.

You can also grab the .pdb if you think you'll ever need to debug or see the line numbers from a stack trace exception.

### Modules[&para;](#Modules)

You'll need to download the modules (files) below and then register them in your Arena.  Sorry, sometimes I turn this stuff into a page that you can easily just import into Arena but I'm sort on time [working on Rock ChMS.](https://github.com/SparkDevNetwork/Rock-ChMS)

## Search Results Page[&para;](#Search-Results-Page)

It all starts with setting up a "Search Results Page" and on that page you will add this module:

*   [Custom/Cccev/Web2/HasselhoffSearchConnector.ascx](http://redmine.refreshcache.com/projects/cccev-web-collection/repository/entry/trunk/Arena/UserControls/Custom/Cccev/Web2/HasselhoffSearchConnector.ascx)
*   [Custom/Cccev/Web2/HasselhoffSearchConnector.ascx.cs](http://redmine.refreshcache.com/projects/cccev-web-collection/repository/entry/trunk/Arena/UserControls/Custom/Cccev/Web2/HasselhoffSearchConnector.ascx.cs)

It's called the Hasselhoff Search Connector.  Don't ask.  Just add it to the page and configure it with these settings:

*   **Search Server URL** -- this is the URL to your search server's search.asmx.  It will be something like "http://servername/_vti_bin/search.asmx"

*   **Search Account Credentials** -- basically a set of three settings for your domain, username and password.  That account needs to be given permissions in the Microsoft Search Server to perform searches.  Don't ask me why Microsoft has that webservice locked down so hard -- I didn't write it. ;)

At the time of this writing, you could see this in action over here on our website: [http://www.centralaz.com/Arena/Default.aspx?page=4272](http://www.centralaz.com/Arena/Default.aspx?page=4272)

## Simple Search Box[&para;](#Simple-Search-Box)

*   [Custom/Cccev/Web2/SimpleSearch.ascx](http://redmine.refreshcache.com/projects/cccev-web-collection/repository/entry/trunk/Arena/UserControls/Custom/Cccev/Web2/SimpleSearch.ascx)

This is a single self contained module that is intended to be a simple search textbox that you can add to your site template.  It will take what the user enters and redirect the user to your search connector page (with the text in the querystring).

At the time of this writing, you could see this the tiny search textbox in the top right corner of any page on our website: [http://www.centralaz.com/Arena/Default.aspx](http://www.centralaz.com/Arena/Default.aspx)