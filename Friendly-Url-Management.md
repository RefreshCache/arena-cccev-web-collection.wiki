# Friendly Url Management[&para;](#Friendly-Url-Management)

Want an easier way to manage your "friendly urls" directly from your Arena site?  Want an easy way to create a QR code using the friendly URL?

![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-web-collection/downloads/misc/FriendlyUrlExample1.png)

## Installation[&para;](#Installation)

1) First, make sure HTTP Redirection is setup/installed on your IIS.  See the [Setup steps listed here](http://www.iis.net/ConfigReference/system.webServer/httpRedirect).

2) There are a few IIS/OS permissions that need to be set in order for the remote application to be able to communicate and effect changes for IIS.  Such as:

*   Give IIS_IUSRS modify rights to the C:\inetpub\&lt;ROOT_FOLDER&gt; folder (where &lt;ROOT_FOLDER&gt; is the root of the site where you maintain your redirect urls.)
*   Give IIS_IUSRS modify rights to the C:\Windows\system32\inetsrv\config\applicationHost.config file

3)...And the module also requires the "*Microsoft.Web.Administration.dll*" in your bin folder.  This DLL comes from IIS7 and [it's documented here](http://learn.iis.net/page.aspx/165/how-to-use-microsoftwebadministration/).

4) Since the module is not really packaged yet, just go [download the modules files (FriendlyUrlMgmt.ascx and FriendlyUrlMgmt.ascx.cs) from the repository](http://redmine.refreshcache.com/projects/cccev-web-collection/repository/show/trunk/Arena/UserControls/Custom/Cccev/Core).

5) Install the module as you normally would and then configure its settings:

![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-web-collection/downloads/misc/FriendlyUrlMgmtSettings.png)