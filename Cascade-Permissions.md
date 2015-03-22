# Cascade Permissions[&para;](#Cascade-Permissions)

<div style="float:right">![](http://codersforchrist.com/images/20111018_CascadeSecurity.gif)</div>
As [described and mentioned in a forum thread](http://community.arenachms.com/forums/post/2626.aspx), this is a little UI to front-end the custom sql stored procedure (cust_arena_sp_setTagPermissions) that was created by the Arena support team.  Upon first usage, this module will automatically fetch that stored procedure from [http://codersforchrist.com/ArenaCommunity/sql/cust_arena_sp_setTagPermissions.gz](http://codersforchrist.com/ArenaCommunity/sql/cust_arena_sp_setTagPermissions.gz) and install it to your Arena database.

_(This slightly modified version of the Arena support team's script removes the hardcoded database names since not all customers use ArenaDB as the name of their production database as well as in their dev or test environments.)_

**Release Notes:**

*   2011-10-18 Rev 5 - works with tags, groups and metrics.
*   2009-09-14 Rev 4 - re-exported as an Arena 2009.1 module.

## Installation[&para;](#Installation)

1.  Download the zip and unzip the page export file (.xml).
2.  Import the page/module under the Administration page or under the main Tags page and be sure to set proper administrative security settings.
3.  Once you import the page/module and visit the new page you will see this:
![](http://codersforchrist.com/images/20080828TP1.gif)
      _Step 1 - if not already installed_
4.  Press the Download and Install button to install the required SQL stored procedure.
5.  If the install of the stored procedure was successful you will see something like this:
![](http://codersforchrist.com/images/20080828TP2.gif)
6.  Press the Continue button to use the module.

## Running / Usage[&para;](#Running-Usage)

1.  Once everything is setup, the module works like this:
![](http://codersforchrist.com/images/20080828TP3.gif)
      _Step 2 - select a tag_
2.  Choose a parent tag by pressing the "..." button.  Use the Profile Browser to pick the tag then press OK:
![](http://codersforchrist.com/images/20080828TP3b.gif)
3.  Lastly, press the Cascade Permissions button.  If successful, you will see something like this:
![](http://codersforchrist.com/images/20080828TP4.gif)