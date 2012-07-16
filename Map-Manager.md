MapManager, using a single interface, allow the user to create, delete and search maps, generate an embed link to put a map in a web site, share your own maps with other users. This is performed interacting with GeoStore. MapManager supports both authentication and definition of access policies to protect maps managed by GeoStore.

**Resources** (maps created by users) are displayed in a grid that describes content by using the following attributes:
* **Name:** name assigned by the user to the resource
* **Owner:** owner of the resource
* **Description:** description assigned by the user to the resource
* **Date Creation:** creation date of the resource
* **Last Update:** last update of the resource

![Application](http://demo.geo-solutions.it/share/mapstorewiki/application.png)

## The application contains several types of widgets.
* **Search-Tool** widgets:
The widget allow you to filter the resources contained in GeoStore and displayed in the grid via a text search. With the Reset button displays all resources.

![Application](http://demo.geo-solutions.it/share/mapstorewiki/searchtool_widgets.png)

* **New Map** widgets:

![Application](http://demo.geo-solutions.it/share/mapstorewiki/newmap_widgets.png)

This widget allows the user to open an iframe containing MapComposer application. The user interacts with it by adding new layers and save the map with a title and description. This action puts the resource in GeoStore.


![Application](http://demo.geo-solutions.it/share/mapstorewiki/newmap_iframe.png)

The resource can be found for viewing, editing, and deleting resources. You can also edit the metadata associated to the map (in accordance with the user's permissions).

![Application](http://demo.geo-solutions.it/share/mapstorewiki/newmap_resource_add.png)

* **Expande All - Collapse All** widget:

This widget allow you to expand and collapse all the resources of the grid

![Application](http://demo.geo-solutions.it/share/mapstorewiki/expande_collapse_widget.png)

* **View Map** widget:

This widget allow you to view the associated resource (MapComposer iFrame).

![Application](http://demo.geo-solutions.it/share/mapstorewiki/viewmap_widget.png)

You do not have the ability to introduce changes to the map.

![Application](http://demo.geo-solutions.it/share/mapstorewiki/viewmap_widget_iframe.gif)

* **Edit Map** widget:

This widget allow you to edit the associated resource (MapComposer iFrame).

![Application](http://demo.geo-solutions.it/share/mapstorewiki/editmap_widget.png)

You have the ability to introduce changes to the map.

![Application](http://demo.geo-solutions.it/share/mapstorewiki/editmap_widget_iframe.gif)

If the map is changed and the user closes the resource without saving it an alert appears

![Application](http://demo.geo-solutions.it/share/mapstorewiki/editmap_widget_iframe_save_alert.png)

* **Delete Map** widget:

This widget allow you to delete the associated resource (MapComposer iFrame).

![Application](http://demo.geo-solutions.it/share/mapstorewiki/deletemap_widget.png)

Alert appears to confirm the deletion of the resource

![Application](http://demo.geo-solutions.it/share/mapstorewiki/deletemap_widget_iframe_alert.png)

* **Edit Metadata** widget:

This widget allow you to edit the metadata associated to the map

![Application](http://demo.geo-solutions.it/share/mapstorewiki/editmetadata_widget.png)

If you press the button opens a form for editing Metadata

![Application](http://demo.geo-solutions.it/share/mapstorewiki/editmetadata_widget_form.png)

* **Clone Map** widget:

This widget allows users to make a copy of a map. The copy is a new map whose owner is the current user. Only authenticated users can clone maps.

![Clone Map button](http://dl.dropbox.com/u/645186/GeoSolutions/cm_button.png)

* **User Manager** widget:

This button opens the User Manager Window, where admins can manage users (i.e. create a new user, search a user, delete an existing user). For readability we describe the User Manager in a different [page](User Manager).

![User Manager Button](http://dl.dropbox.com/u/645186/GeoSolutions/um_button.png)

<!---* **Social links** widget:

Users can share maps on Facebook or Twitter clicking on the corresponding buttons. The shortened shared url (e.g. http://goo.gl/OfvKK, link broken) opens the selected map in Map Composer.

![Social Links](http://dl.dropbox.com/u/645186/GeoSolutions/social_links.png)-->

## UML Class Diagram

This section describes the Javascript classes that implement the Map Store Manager application.

This is the complete UML Diagram:

[UmlMapStoreManager](Uml Map Store Manager)

This is the list of core classes:

1. [MSMPanel](MSMPanel class)
2. [MSMGridPanel](MSMGridPanel class)
3. [MSMIframe](MSMIframe)
4. [MSMPagingToolbar](MSMPagingToolbar)
5. [EXT.form.TextField](Ext.form.TextField)
6. [Ext.ux.grid.RowExpander](Ext.ux.grid.RowExpander)
7. [Ext.XTemplate](Ext.XTemplate)
8. [Ext.data.JsonStore](Ext.data.JsonStore)
9. [MSMLogin](MSMLogin class)
10. [MSMUserManager](MSMUserManager class)
11. [Google.Shortener](Google.Shortener class)
12. [GeoStore.ContentProvider](GeoStore.ContentProvider class)
13. [GeoStore.Maps](GeoStore.Maps class)
14. [GeoStore.Users](GeoStore.Users class)
15. [Uri](Uri class)