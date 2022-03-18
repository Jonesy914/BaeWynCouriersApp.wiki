## Overview
The ‘Deliveries’ menu item is available to all users, but what options are visible to the user will depend on their access level. All users that are access level 3 (Logistics Coordinator) or above will be able to add, update and search for all delivery records within this form. Users with an access level of 4 (Couriers) can search for delivery records that have been assigned specifically to them, they can also accept and complete these delivery records.
The details that a delivery record can hold are as follows:
* Client
* Delivery date
* Time slot
* Assigned courier
* Status code

## Office User Controls
All the details of a delivery record are required and cannot be set to blank within the application. The client is selected from a drop-down list displaying all available client records. The delivery date is chosen from a date time picker. Deliveries can only be set to Mondays through Saturdays. Choosing a date that is a Sunday will alert the user with message box and automatically change the date to the following Monday. 

![DeliverySunday](https://user-images.githubusercontent.com/92300463/159078694-fc7cad43-5235-4510-b202-4f61934604a0.png)

A delivery also cannot be set to a date that is before the current date, doing so will display a message box to the user and change to date to the current day. 

![DeliveryPastDate](https://user-images.githubusercontent.com/92300463/159078726-ecccbaac-4bb6-4100-9fb5-7505bd9e1c49.png)

The time slot is chosen from a drop-down list of 15-minute blocks between the hours 08:30 and 16:30. The courier is chosen from a drop-down list displaying all courier users. 
Upon proceeding to add a new delivery record, if the time slot for the chosen courier clashes with their lunch break hour the user will receive a message box informing them of this and cancel the process. 

![DeliveryTimeSlot](https://user-images.githubusercontent.com/92300463/159078877-b8885040-e6b3-4b8c-bad0-00720848e102.png)

Similarly, if the courier has already been assigned to the chosen time slot for another active delivery the user will be informed of this, and the process will be cancelled. 

![DeliveryExists](https://user-images.githubusercontent.com/92300463/159078911-12a1a11b-c95b-4241-8b89-1ccc21391949.png)

Cancelled or completed deliveries are not considered as part of this check.
When a new delivery record has been added, it will be assigned a status code indicating that it is an unaccepted delivery. This is one of four status codes that a delivery record can be assigned to. The delivery status codes, and their meanings are as follows:
* U – Unaccepted
* A – Accepted
* C – Completed
* X – Cancelled

Updating a delivery record will go through the same checks as adding one. The user will need to select a delivery record from the data grid view before an update can be done. If no delivery record has been selected before attempting to update, the user will receive a message box to inform them.

![DeliveryUpdateError](https://user-images.githubusercontent.com/92300463/159079792-b317e6b0-8303-47aa-8bb6-65e06923f313.png)

A delivery record cannot be removed from the database, but instead can be set to the cancelled status. This does not remove the record from the search results, but this could be changed in future with further development if necessary.
## Courier User Controls
A courier user has access to the ‘Search’ button, but this will only query the database for delivery records that are assigned to them and are either set to the ‘unaccepted’ or ‘accepted’ status codes. Completed and cancelled deliveries are excluded to avoid search result piling up over time. From here they can select a record from the data grid view and set the delivery as accepted and completed using the ‘Accepted’ and ‘Completed’ buttons respectively. Similar to the update process, if no delivery record has been selected before using either of these buttons a message box will display informing them to do so.

![DeliveryCourierAccept](https://user-images.githubusercontent.com/92300463/159080081-43b29a2b-d698-45cd-8619-9be468dfa63f.png)