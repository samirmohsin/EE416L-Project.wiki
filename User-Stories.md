### User Management

**Feature 1: A display area to create an account to use the website**
* Create a popup window if a user wants to create an account
* In the popup window, prompt the user to enter all information needed to create an account (first name, last name, email, userID, password)
* Check to see if an account already uses that email, if they do, notify the user that the email is already in use
* After successful creation, send an email to verify the account
* After successful verification, send a confirmation email of account creation

**Feature 2: A display area to login to an account already made**
* On the account splash screen, prompt the user to enter their user id and password
* Confirm that the email password combination is valid by checking if it exists on the database
* Send a message from the server to the website saying if the email password combination is valid or not
* If the login failed, prompt the user saying the entered information is not correct, and tell them to try logging in again

**Feature 3: A display area where users are able to create new projects**
* Prompt the users once they are logged in to create a new project by entering a name, description, and projectID
* Send this information to the server
* If the project can be created successfully, confirm the creation of the project by storing the project information on the server
* If the projectID is already in use, prompt the user to enter another projectID
* After storing the project on the server, show the project management page to confirm to the user that the project has been successfully created

**Feature 4: Store all login information on a database**
* Establish connection with the database
* Pass login credentials as tokens or hashes
* Have appropriate columns or fields in the database to store information
* Send flag if the database was able to store information

**Feature 5: Encrypt all user information so that is secure**
* Collect user information from appropriate fields
* Use authentication service to generate token for information
* Store encryption safely in a database

**Feature 6: Utilize an API to get information stored on the database and use it on the website**
* Verify username and password with stored credentials 
* Retrieve requested attributes from the database 

### Resource Management

**Feature 1: A display area which shows the capacity of HWSet1 and HWSet2.**
* See the capacity of HWSet 1 displayed so that I can determine how many units exist in total for the set
* See the capacity of HWSet 2 displayed so that I can determine how many units exist in total for the set
* See the capacities of HWSet1/2 displayed side-by-side so that I can compare the total existing units for both and determine which one to use
 
**Feature 2: A display area which shows the availability of HWSet1 and HWSet2.**
* See the availability of HWSet 1 displayed so that I can know how many units I can check out from the set
* See the availability of HWSet 2 displayed so that I can know how many units I can check out from the set
* See the availabilities of HWSet1/2 displayed side-by-side so that I can compare their availabilities and determine which would be best for me to use
 
**Feature 3: A database where the HW information can be stored and can be retrieved from.**
* See the capacity of HWSet 1 updated when another user alters its capacity so that I can know how much capacity is currently available in the set
* See the capacity of HWSet 2 updated when another user alters its capacity so that I can know how much capacity is currently available in the set
* See the availability of HW Set 1 updated when another user alters its availability so that I can know how much availability (if any) is there in the set
* See the availability of HW Set 2 updated when another user alters its availability so that I can know how much availability (if any) is there in the set
* Be notified by the application when there is no capacity remaining in HW Set 1, so I can update my checkout proceedings
* Be notified by the application when there is no capacity remaining in HW Set 2, so I can update my checkout proceedings
* Be notified by the application when there is no availability remaining in HW set 1, so I can know not to checkout from it
* Be notified by the application when there is no availability remaining in HW set 2, so I can know not to checkout from it

**Feature 4: A display area that shows how many units of HWSet1 and HWSet2 user wants to checkout and later check-in.**
* Input how many units I want to checkout from HW set 1, so I can utilize those units
* Input how many units I want to checkout from HW set 2, so I can utilize those units
* Input how many units I want to check in from HW set 1, so that I can return them when I am no longer using them
* Input how many units I want to check in from HW set 2, so that I can return them when I am no longer using them
* Be notified when I am checking out too many units (more than are available) from HW set 1, so that I can review my checkout
* Be notified when I am checking out too many units (more than are available) from HW set 2, so that I can review my checkout
* Be notified when I am checking in too many units (more than I previously checked out) from HW set 1, so that I can re-adjust my check-in
* Be notified when I am checking in too many units (more than I previously checked out) from HW set 2, so that I can re-adjust my check-in
* Be notified when I am checking in units to HW Set 1 when I previously checked them out from HW Set 2, so I can correct my check-in to the right HW set
* Be notified when I am checking in units to HW Set 2 when I previously checked them out from HW Set 1, so I can correct my check-in to the right HW set

### Data Access 

**Feature 1: search through and preview datasets based on specific interests**
* A display area that lists out the datasets
* Access to any of the datasets on the list
* Input filters based on types of data desired by the user

**Feature 2: download certain datasets as a zip file to manage for my own projects**
* Provide users broader access with the ability to download datasets as a zip file




