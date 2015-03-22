# Campus Calendar[&para;](#Campus-Calendar)

The "Hasselhoff" custom calendar developed by the team at Central Christian Church was primarily created to deal with our need to display campus based events on a calendar once a person had previously set their desired campus during a visit to another page on the site.  About a year later the campus calendar was changed slightly to deal with the removal of the "select your campus" feature from our new "007" website.  Instead, the now calendar lets the visitor choose a campus from a list in order to filter and color code the events displayed.

**Default Calendar View**

![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-web-collection/downloads/misc/calendar-example.png)

**List View**

![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-web-collection/downloads/misc/list-view.png)

**Tag-Cloud View**

![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-web-collection/downloads/misc/tag-cloud.png)

This module was not built with re-usability in mind.  It was created rather quickly on a deadline and therefore is **not a trivial undertaking** to set up on an Arena website.  It has three "views" including the default calendar view, a list, view and a tag-cloud view. Although it's somewhat modular, speaking frankly, it's a mess of javascript and modules that are tightly coupled together.  The following blueprints diagram the components used and depict the basic architecture.

![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-web-collection/downloads/misc/EventCalendarModule_blueprints.png)

We're using [these proposed, well-defined event names](http://community.arenachms.com/Wiki/view.aspx/Proposed_Core_Additions/JQuery_Event_Pooling) to trigger the views in jquery.  This is useful to know if you want to develop your own module for some other view you have in mind:

*   CALENDAR_INFO_CHANGED
*   CALENDAR_VIEW_CHANGED

## Support?[&para;](#Support)

Since we're devoting our resources to help develop and move to [the Rock-ChMS system](http://www.sparkdevelopmentnetwork.com/), we're _not able to support everyone's attempt_ to set our Arena modules up on their websites.  However, we asked the team at Shepherd of the Hills Church to take a crack at documenting their steps when they set it up.  What follows is largely from their effort and we thank them!

## Installation[&para;](#Installation)

These instructions to install the Hasselhoff Calendar are based on Arena 2011.1.500 and files found on redmine 7/17/2012 and were created by our good friends at Shepherd Church of the Hills.

### Installing the basics[&para;](#Installing-the-basics)

1.  Basic modules will be found here [http://redmine.refreshcache.com/projects/cccev-web-collection/](http://redmine.refreshcache.com/projects/cccev-web-collection/)
    *   a.    `\include\scripts\Custom\Cccev\lib\jquery-ui-1.8.13.min.js`
    *   b.    `\UserControls\Custom\Cccev\Web2\css\calendar.css`
    *   c.    `\UserControls\Custom\Cccev\Web2\css\fullcalendar.css`
    *   d.    `\UserControls\Custom\Cccev\Web2\css\images\ui-bg_flat_100_e9e9e9_40x100.png`
    *   e.    `\UserControls\Custom\Cccev\Web2\css\images\calendar-loading.gif`
    *   f.    `\UserControls\Custom\Cccev\Web2\js\eventcalendar.min.js`
    *   g.    `\UserControls\Custom\Cccev\Web2\js\eventCalendar-controls.min.js`
    *   h.    `\UserControls\Custom\Cccev\Web2\js\fullcalendar.min.js`
    *   i.    `\UserControls\Custom\Cccev\Web2\HasselhoffCalendarControlPanel.ascx`
    *   j.    `\UserControls\Custom\Cccev\Web2\HasselhoffEventCalendar.ascx`
    *   k.    `\UserControls\Custom\Cccev\Web2\HasselhoffEventCloud.ascx`
    *   l.    `\UserControls\Custom\Cccev\Web2\HasselhoffEventList.ascx`
    *   m.    `\UserControls\Custom\Cccev\Web2\HasselhoffEventList.ascx.cs`
    *   n.    `\WebServices\Custom\CCCEV\Web2\CampusService.asmx`
    *   o.    `\WebServices\Custom\CCCEV\Web2\EventsService.asmx`
    *   p.    `\WebServices\Custom\CCCEV\Web2\PromotionService.asmx`
2.  Put Framework Utils dll in bin folder [http://redmine.refreshcache.com/projects/cccevframeworkutils](http://redmine.refreshcache.com/projects/cccevframeworkutils)
3.  Put  Data Utils dll in bin folder [http://redmine.refreshcache.com/projects/cccevdatautils](http://redmine.refreshcache.com/projects/cccevdatautils)
4.  Load 2 SQL Stored Procedure (quickly squirreled up into [the files section found here](http://redmine.refreshcache.com/projects/cccev-web-collection/files))
    *   a.    `cust_cccev_webu_sp_get_eventsByDateRangeTopicAndCampus`
    *   b.    `cust_cccev_webu_sp_get_eventsByMonthTopicAndParentID`
5.  Page must load js to load the cloud and list to work (Didn’t find on redmine) `templates/cccev/hasselhoff/js/jquery.templ.min.js`
6.  Note that in calendar.css the event description won’t be hidden unless the calendar is in a `#content` div

### Campuses[&para;](#Campuses)

1.  Under Administration > Organizations you should have campuses filled out under the campus tab
![](/attachments/download/181)
2.  In order for the control module to show campuses it must be in the lookup table under GUID of 'fb0ac12e-630c-4792-bf9e-32442d7fea62' refer to here for proper fields [http://community.arenachms.com/wiki/TopicView.aspx?Topic=/Wiki/Proposed_Core_Additions/Campuses_Extension_Via_LookupType](http://community.arenachms.com/wiki/TopicView.aspx?Topic=/Wiki/Proposed_Core_Additions/Campuses_Extension_Via_LookupType)
![](/attachments/download/182)
3.  Colors for the campuses will be found in `UserControls/Custom/Cccev/Web2/css/calendar.css` each campus will be in their own div labeled campus_1, campus_2, ...

### Put it together[&para;](#Put-it-together)

1.  Early versions of the calendar can be seen on the "blueprints here": [http://www.codersforchrist.com/images/20100804_EventCalendarModule_blueprints.png](http://www.codersforchrist.com/images/20100804_EventCalendarModule_blueprints.png)
This will give you an idea how everything works the new "007" version of the calendar which no longer has the dependencies for the campus to be selected before the calendar is view, but gives an overall view of what the church with the campuses are doing as a whole.
2.  All 4 modules should be put on one page. The control would most likely be placed on a right or left slot and the EventCalendar, EventList and EventCloud would be put in a bigger main slot.

## Troubleshooting Calendar Events[&para;](#Troubleshooting-Calendar-Events)

If you run into the situation where an event is incorrectly spanning multiple days on the calendar (when you really wanted it to show up several times on different days on the calendar), you should adjust the event's end date to be the same as the start date, and then add the needed occurrences for the event as described in [Mark's shaky cam video](http://vimeo.com/20751768)

![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-web-collection/downloads/misc/troubleshooting-events.png)
