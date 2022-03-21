# Welcome to the BaeWynCouriers App wiki!

## Introduction

The BaeWynCouriers App has been designed in accordance with the requirements provided by the company BaeWyn Couriers. The business requires the ability to manage their clients, both contracted and non-contracted. Deliveries for these clients can be created and maintained. A client that has a contract pays the business £50 a month. Deliveries for contracted clients each cost £2.50 while non-contracted clients pay £10. Reports on various statistics regarding clients, deliveries and their monetary values can be generated. This is a WinForms application written in C# and connects to a SQL server database file located in separate solution. 

## Access Levels

Certain features within this app are accessible only to users of a particular role. The app was built was access levels predetermined by the requirements, these access levels and their associated roles are as follows:
* Owner/Manager – Access Level: 1
* Admin – Access Level: 2
* Logistics Coordinator – Access Level: 3
* Courier – Access Level: 4

## Test User Profiles

Before accessing the main application the user is required to log in. Test user profiles are available for every access level in order to do so. These user credentials are as follows:
* Access Level: 1 - Name: John Smith - Password: password123
* Access Level: 2 - Name: Samuel Jones - Password: qwerty123
* Access Level: 3 - Name: Lucy Williams - Password: asdf123
* Access Level: 4 - Name: Tom Evans - Password: zxcv123

## App Start-up

On opening the app, the user will be required to enter their name and password to log in. If the inputted credentials are not valid, a message will display to inform the user of this. 

# ![LoginError](https://user-images.githubusercontent.com/92300463/159077140-127a9637-0757-46ce-a8f9-e3d43deacaf0.png)

A successful login attempt will navigate the user to the initial menu form displaying all menu items the user has access to see. 

![MainMenu](https://user-images.githubusercontent.com/92300463/159077500-e1708312-7998-4380-af91-b202b24a8507.png)

The user’s name displays at the top of this form to confirm who is currently logged in. From this menu screen there is the option to exit out of the application using the ‘Exit’ button or to log out and return to the previous Login form using the ‘Logout’ button.

Clicking on a menu item expands the form to the right and displays the controls for the selected item.

