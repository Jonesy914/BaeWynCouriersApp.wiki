## Overview
The ‘Reports’ menu item is available to users that are access level 3 (Logistics Coordinator) and above. There are a total of four reports within this form. The names and description of these reports are as follows:
* Courier Assignments – obtains all assignments for a courier for a day.
* Month’s Assignments – obtains all assignments for all couriers for the current month.
* Contract/Non-Contract – obtains all assignments split between contracted and non-contracted clients for a selected month.
* Month’s Client Value – obtains the values of all contracted clients, client contracted deliveries, non-contracted deliveries, and the sum of these three for a selected month.

Manager and Admin users have access to all four reports while the Logistics Coordinator can only sese the first two: ‘Courier Assignments’ and ‘Month’s Assignments’. The Logistics Coordinator is only concerned with reports relating to courier activity.

## Generating Reports
### Courier Assignments
The ‘Courier Assignments’ report requires the user to select a courier from the drop-down list and a day using the date time picker. Results are displayed in a data grid view.

![Report1](https://user-images.githubusercontent.com/92300463/159080668-6ffcd375-95f3-4ae6-bd11-10e6670b4759.png)

### Month’s Assignments
The ‘Month’s Assignments’ report does not have any selectable options and can simply be generated using the ‘Search’ button. Results are displayed in a data grid view.

![Report2](https://user-images.githubusercontent.com/92300463/159080683-2b28732a-792c-4599-953a-c8dd843b0077.png)

### Contract/Non-Contract
The ‘Contract/Non-Contract’ report requires the user to select a date from the date time picker, the month of the selected date is used by the search query. This chosen month is displayed via a read-only text box. Results are displayed in two data grid views, one for contracted deliveries and another for non-contracted deliveries.

![Report3](https://user-images.githubusercontent.com/92300463/159080699-a0339514-0bc8-4e01-b606-0ced530e1df6.png)

### Month’s Client Value
The ‘Month’s Client Value’ report also requires the user to select a date and will determine the month from this to search for. Results are displayed as four text boxes. 

The meaning of these values are as follows:
* Contracted Clients Value - the total monthly intake worth of all currently contracted clients.
* Contracted Deliveries Value – the total value of all completed deliveries for clients that have a contract with the company
* Non-Contracted Deliveries Value – the total value of all completed deliveries for clients that do not have a contract with the company
* Total Month Value – the sum value of all the above figures.

![Report4](https://user-images.githubusercontent.com/92300463/159080718-4978ca9e-af6d-45ae-9b9f-9013812d97a8.png)
