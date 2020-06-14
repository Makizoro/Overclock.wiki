![](https://user-images.githubusercontent.com/58662650/84597550-f47cbe80-ae64-11ea-9fa6-1b0f5bff14c4.png)

Description:

The sequence starts with showing the instance of the login screen.

At any point prior to submitting login credentials, the user can click register to show the instance of the registration page

The login page will display fields to accept login data from the user.

After the user enters and submits login data, the app will validate this data with the lamp server. It will receive data back including a valid or invalid flag as a response and the user type.

If the response is invalid, the user will be notified through an error message and the sequence will restart.

If the response is valid, then the user type is set based on the sql response data and an instance of the Home page is displayed