## Overview
The ‘Client’ menu item is available only to Manager and Admin users. This part of the system allows the user to add and update client records as well as search and view existing clients. The details that a client record can hold are as follows:
* Business name
* Address
* Phone number
* Email address
* Additional notes
* Contracted

## Add a Client
The business name is the only field that is required for a client record to be added. A message box will display if this field is empty. 

![AddClientValidation](https://user-images.githubusercontent.com/92300463/159077864-13ac25c2-7188-452b-aa92-af537d4c2201.png)

The contracted option is also required but this can only be set as one of two options - true or false. The default for this being false if not changed. 

## Update a Client
Searching for clients and selecting one from the data grid view will display its details in the form. The record can then be updated from here. Similar to adding a new client, the business name cannot be set to an empty text. Attempting to update without selecting a record from the data grid view beforehand will result in a message box displayed to the user.

![UpdateClientNull](https://user-images.githubusercontent.com/92300463/159077912-543855f3-460c-4512-9147-c3f6dc2fe28a.png)