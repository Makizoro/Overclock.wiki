![](https://user-images.githubusercontent.com/58662650/84594736-9cd65700-ae54-11ea-9901-d31d4ecaf73a.png)

Description:

CSI User:
	Edit CSI
		Includes:
			Update CSI
	Accept User
		Includes:
			Update User
	Login User
		Includes:
			Search Users
		Extends:
			Invalid Login
	View Clubs
		Includes:
			Search CSI
		Extends:
			View Profile
				Includes:
					Search Events
	View Society
		Includes:
			Search CSI
		Extends:
			View Profile
				Includes:
					Search Events
	View Interest Groups
		Includes:
			Search CSI
		Extends:
			View Profile
				Includes:
					Search Events
			

User:
	Create Request
		Includes: Search CSI
		Extends: Submit Request
	Login User
		Includes:
			Search Users
		Extends:
			Invalid Login
	View Clubs
		Includes:
			Search CSI
		Extends:
			View Profile
				Includes:
					Search Events
	View Society
		Includes:
			Search CSI
		Extends:
			View Profile
				Includes:
					Search Events
	View Interest Groups
		Includes:
			Search CSI
		Extends:
			View Profile
				Includes:
					Search Events

Admin:
	Login User
		Includes:
			Search Users
		Extends:
			Invalid Login
	View Clubs
		Includes:
			Search CSI
		Extends:
			View Profile
				Includes:
					Search Events
	View Society
		Includes:
			Search CSI
		Extends:
			View Profile
				Includes:
					Search Events
	View Interest Groups
		Includes:
			Search CSI
		Extends:
			View Profile
				Includes:
					Search Events
	Review CSI
		Extends:
			Update CSI
			Update User