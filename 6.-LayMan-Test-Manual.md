# Layman Test Manual

(LayMan version 1.0)

{{TOC}}

This manual describes how to test that LayMan works. 

It contains

* steps you should perform,

RESULTS: you should observe 

and 

CHECKS: you should do.

It also contains some _ADVANCED: checks that allow you to look under the hood,_ but these are not necessary to make sure that the system works. 

For testing (especially for Access Control) it is good to use *two different browsers* (e.g Chromium and Firefox). One is used for user management and you log in as a Liferay admin (we call it *admin browser*). The other one is used for testing itself and you log in as testing users (we call it *user browser*). It is not a must but it helps to keep the things ordered. Whenever you log-out and log-in as a different user, the best thing to do is to close the entire browser and open it again to make sure you receive relevant test results. (Unless you like to test the behaviour "what happens if one user logs out and another person comes...")

# Initial Setup

_Do *NOT* skip this step. It ensures that new things such as workspace or schema can be created._

In admin browser:

* Create new Liferay user
* Create new Liferay role
* Assign the new role to the new user
* Assign "LMadmin" role to the user (so the user will be allowed to delete)

_ADVANCED: Check in GeoServer (as admin): Liferay user is GeoServer user. Liferay role is GeoServer group (but in lowercase). Liferay roles assignement matches to GeoServer groups membership._

# Basic Functionality

In user browser:

* Log in as the new user.

## Publish from Files panel

_HINT: Detail instructions how to "publish from file":http://redmine.ccss.cz/projects/pprd/wiki/Publish_from_file are in the User Manual._

### Publishing vector

h4. Upload

* Upload zipped shapefile

RESULT: The file is unzipped and shown in the Files panel.

h4. Publish

* Select the uploaded file a choose 'Publish'

CHECK: The role that was created and assigned in the 'Initial setup' now appears in the 'Publish to' dropdown list.

* Fill in the publication form as described in the User Manual. Make sure you fill in all the fields so you will be able to check the proper layer configuration later on. Don't forget to create metadata link. 'Publish as' field leave on the default "As new" value. 

* Click 'Publish'

RESULT: The system processes the request and finally new data appears in the Data panel and new layer appears in the Layers panel. The data in Data panel and the layer in the Layers panel is shown in the group it has been published to.

h4. Settings

* Select the published layer. Click 'Settings'.

CHECK: The configuration you have filled in is in place and correct.

* Change some settings and click 'Save'.

* Open the settings dialog again.

CHECK: The values have been changed as appropriate. You can close the dialog.

h4. Styler

* Select the published layer. Click 'Styler' in the layer menu. 

RESULT: The Styler opens. The layer can be selected in the Layers panel. Select the layer and the layer is shown.

h4. Add to Map

* Return to Spatial Data Manager. 

* Select the published layer. Click 'Add to map'.

RESULT: Map opens. The layer is added and can be shown.

### Publishing raster

Repeat the process you did with vector, with the following differences:

* Instead of zipped shapefile, use GeoTiff
* The raster data do not appear in the Data panel
* You don't need to test the Styler

## Publish from Data panel

The User Manual for publishing from Data panel is "here":http://redmine.ccss.cz/projects/pprd/wiki/Publish_from_database

###  Publishing from database table

* Prepare some data in database table. (You could publish a file, delete layer only and database table remains if you like.)

Repeat the process you did with shapefile, with the following differences:

* You don't upload anything, you select the table in the Data panel
* You cannot select a group you publish into. The data is always published into the same group as it already is in the database.
* Be sure you fill in the EPSG

###  Publishing from database view

* Create some view in the database.

* Repeat the process you did for the database table, but this time select your view.

##  File download

User manual on downloading is "here":http://redmine.ccss.cz/projects/pprd/wiki/Download_data

* Select a file in Files panel. Select 'Download' from the file menu.

RESULT: The file download dialog is opened, you can download the file.

##  Data update

* Publish a layer from file. (User manual is "here":http://redmine.ccss.cz/projects/pprd/wiki/Publish_from_file) Check the layer.

* Change the data in the file

* "Update layer data as described in the User Manual":http://redmine.ccss.cz/projects/pprd/wiki/Update_layer_data. 

* Open the layer and check that the layer has changed.

##  Delete

_NOTE: To be able to delete, the user have to have the "LMadmin" Liferay role assigned._

User manual on deleting is "here":http://redmine.ccss.cz/projects/pprd/wiki/Delete

###  Delete file

* Select a file to delete in the Files panel, click 'Delete'

RESULT: The file is deleted, it disappears from the Files panel.

###  Delete layer only

* Select a vector layer to delete, click 'Delete layer only'

RESULT: The layer is deleted, it disappears from the Layer panel. The underlying data is not deleted.

###  Delete layer and data

* Select a vector layer to delete, click 'Delete layer and data'

RESULT: Both the layer and the underlying data are deleted. The layer disappears from the Layer panel and the data disappears from the Data panel.

###  Delete raster layer

* Delete raster layer

RESULT: The layer is deleted, it disappears from Layers panel.

#  Access Control

##  Secured layers

_Summary: Publish a layer. Make sure the group members see the layer and the non-members don't. Add group member, he can see the layer. Remove group member, he cannot see the layer. Check in LayMan, Map and Styler._

In user browser:

* Log-in as some testing user.

* Publish a layer within some group. In 'Read Access' section, keep the layer secured and do not grant the read access to any other group.

* Make sure you can see the layer in the Map and in the Styler. After you open the Map with 'Add Layer' button, keep the Map URL for further use. Keep the Styler URL as well.

* Close and re-open the browser, log-in as a different member of the same group. 

CHECK: You can see the layer in the Layer Manager, in the Map and in the Styler.

* Close and re-open the browser, log in as a different user, who is NOT the member of the group.

CHECK: You cannnot see the layer in the Layer Manager. You cannot see the layer in the Map (use the URL from the previous step - an error is shown and no layer appears). You cannot see the layer in the Styler (use the URL from previous step).

In admin browser:

* Add some user to the group.

In user browser:

* Close and re-open the browser, log in as the user added in the previous step. 

CHECK: You can see the layer in the Map, in the Styler and in the Layer Manager.

In admin browser:

* Remove some user from the group. 

In user browser:

* Close and re-open the browser, log in as the user removed in the previous step.

CHECK: You can not see the layer neither in the Map, nor Styler, nor LayMan.

##  Access Granting

###  First case

_Summary: Publish new layer, grant access to some group. Make sure that this group can read it, but not edit, the owner can do anything and the others nothing._

In user browser:

* Publish new layer within some group. In 'Read Access' section, grant access to some other group. Make sure the layer works for you. After clicking 'Add to Map' button, keep the map URL for further use. 

* Close and re-open the browser, log in as a user who is a member of the other group, but not of the first one.

CHECK: You can show the layer in the Map. (You can "use the 'Available layers' icon":http://redmine.ccss.cz/projects/pprd/wiki/Show_the_layer_in_the_Map#2-Show-available-layers-in-the-Map)

CHECK: You don't see the layer in the Layer Manager. 

* Close and re-open the browser, log in as a user who is not a member of any of these groups. 

CHECK: You can not show the layer in the map. (Use URL from the first step - error appears and no layer is shown)

CHECK: You don't see the layer in the Layer Manager.

###  Second case

_Summary: Grant access to second group. Check that this group can read it as well._

In user browser:

* Close and re-open the browser, log in as a member of the group that owns the layer. 

* Open layer Settings. Grant access to yet another group.

* Close and re-open the browser. Log in as a user who is a member of the third group, but not a member of the first two groups.

CHECK: You can see the layer in the Map. (You can "use the 'Available layers' icon":http://redmine.ccss.cz/projects/pprd/wiki/Show_the_layer_in_the_Map#2-Show-available-layers-in-the-Map)

###  Third case

_Summary: Remove some group from the granted list. It can no longer see the layer._

In user browser:

* Close and re-open the browser, log in as a member of the group that owns the layer.

* Open layer Settings. Remove some group from the 'Allow' list. Click 'Save'.

* Close and re-open the browser, log in as the member of the group that was removed from the list. (And who is not a member of the groups that should still see the layer.)

CHECK: You can not see the layer in the Map. (You can use the URL from the First case.)

##  Public layers

###  First case

_Summary: Unsecure a secured layer. Anyone can display the layer, even when he/she is not logged-in at all._

In user browser:

* In layers panel, select the secured layer. 

* Open Settings, and in the 'Read Access' uncheck the 'Secure layer' checkbox. Save. 

* Close and re-open the browser. Do not log in. 

CHECK: You can display the layer in the map. (You can "use the 'Available layers' icon":http://redmine.ccss.cz/projects/pprd/wiki/Show_the_layer_in_the_Map#2-Show-available-layers-in-the-Map)

###  Second Case

_Summary: Publish a public (unsecured) layer. Anyone can see it. Still only the members of the owning group can edit the layer. Secure the layer and check that it is secured._

In user browser:

* Log in and publish a new layer. In the 'Read access', uncheck the 'Secure layer' checkbox.

* Close and re-open the browser. Do not log in. 

CHECK: You can display the layer in the map. (You can "use the 'Available layers' icon":http://redmine.ccss.cz/projects/pprd/wiki/Show_the_layer_in_the_Map#2-Show-available-layers-in-the-Map)

* Log in as some user who is not a member of the owning group. 

CHECK: The layer is not shown in the Layer Manager.

* Close and re-open the browser, log in as a member of the owning group. 

* Open the Settings dialog and check the 'Secure layer' checkbox. Save.

* Close and re-open the browser, log in as some user who is not a member of the owning group.

CHECK: You cannot show the layer in the map. (You can use the URL from the First Case of Access Granting above. An error appears and no layer is shown.)





Have you made it here? Congratulations! Well done! Now have a rest :-)