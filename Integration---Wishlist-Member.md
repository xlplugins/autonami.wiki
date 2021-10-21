## Importer

The store owner needs to run the importer first, which will parse the existing wishlist members data and normalize the data in the Autonami wishlist member specific table.
![](http://imgwxl.com/a/2021-10-21-12:56:11.png)

After that you will see the following WLM integrated features:

## Filters 
We have 4 filters. Which can be used in contact filtering, audiences etc.
* Membership Level
* Membership Status
* Registration Date
* Expiration Date

![](http://imgwxl.com/a/2021-10-21-17:17:15.png)

## Contact
Integration brings a new tab named 'Wishlist Member' and it lists all of their membership level details.

![](http://imgwxl.com/a/2021-10-21-13:45:38.png)

## Export
This integration adds Level status, Registration Date and Expiration Date of every contact for export.

![](http://imgwxl.com/a/2021-10-21-17:18:19.png)

**Exported data view**

![](http://imgwxl.com/a/2021-10-21-13:15:41.png)

Suppose 3 Levels, then 3 X 3 = 9 columns. {Level} Status, {Level} Registeration Date, {Level} Expiration Date for each Level.


## Events
This integration adds 5 events
* User Submits a Registration Form
* User Added to Membership Level
* User Removed from Membership Level
* User Membership Level Cancelled
* User Membership Level Expired

![](http://imgwxl.com/a/2021-10-21-17:20:35.png)


## Actions
This integration adds 6 actions
* Add User to Pay Per Post
* Remove User from Pay Per Post
* Add User to Level
* Remove User from Level
* Cancel User Level
* Move User to Level

![](http://imgwxl.com/a/2021-10-21-17:21:55.png)

## Rules
This integration adds a rule
* Membership Level

![](http://imgwxl.com/a/2021-10-14-17:24:38.png)


## Merge Tags
This integration has 6 merge tags that come as per their events.

* Membership Level Name {{wishlist_member_level_name}}
* Membership Level ID {{wishlist_member_level_id}}
* Membership Level Expire Date {{wishlist_member_level_expire_date}}
* Registration Form ID {{wishlist_member_form_id}}
* Registration Form Title {{wishlist_member_form_title}}
* Registration Form Fields {{wishlist_member_form_field}}

![](http://imgwxl.com/a/2021-10-21-15:48:12.png)