![](https://user-images.githubusercontent.com/58662650/84596992-2429c780-ae61-11ea-9684-9080ac0e5a06.png)

Description:

The user enters the system and the login page provides the interface. The user can choose to login or click register

If the user clicks register, the register page interface will open where the user can submit credentials. An sql command will be sent to validate these credentials. The user will then be logged in automatically upon successful credential validation

When the user enters login details and requests to log on, and sql command is sent to the lamp server mysql database to validate credentials

Upon successful login, the user is sent to the home page which provides the interface. SQL commands are sent to retrieve the clubs, societies and interest groups to display them. Depending on the type of user (normal, CSI_user, or admin); the app will allow/disallow certain functionality).
	If the user is an admin, they will be able to review CSI request forms and accept/reject them
	If the user is a normal user, they will be able to open a request form and submit it for review

When a CSI profile page is opened, an sql command is sent to retrieve events that the CSI is part of. When

When the user clicks the View Events button, a list of events that the CSI is part of is displayed