Open images in a new tab for larger size

## Storyboard: Logging in, Browse Users, Add Friend and Make a Trade
![StoryBoardBrowseSkillsAddFriend](https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/Storyboard.png)

## Login Screen
<img src="https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/LoginScreen.png" width="250">

This story board goes through a "Login", "Search", "Make a Friend" and "Make a trade" use cases. 

Text Fields:
* Username
* Password

Three Buttons:
* Login - With a correct username and password the user gains access to the application
* Forgot login/password - If the user forgets either their username or password they can press this button to begin the re-authentication process
* Create New Account - Press this button to create a new account 

## Main Search Screen
<img src="https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/MainSearchScreen.png" width="250">

One Text Field: 
* Search for User or Skill: Type in a skill or username you wish to find and press search

Four Buttons:
* Search: Begin a textual query after inputting text into the text field
* Browse All Skillz: Shows a list of all available skills on the application
* Browse All Users: Shows a list of all users you may interact with
* My Profile: Shows the user their own profile

## Search Results screen for Browse All Skills and Browse All Users
<img src="https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/MainSearchUser.png" width="250"><img src="https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/SearchScreenResults.png" width="250">

One Text Field: 
* Search by text. Similar to the previous screen, you may search for user or skill by textual query

Buttons:
* 0-n Users or Skills buttons: Pressing any of these buttons will take you to a skill description or a user profile.
* Arrow Button: Show list of categories that can refine skills shown
* One Scroll Bar

## Details of Skills
<img src="https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/SkillDetail.png" width="250">

Text View:
* Skill Name: name of the skill you are looking at
* Description: a more detailed text of the skill you are looking at

Two Buttons:
* Add Skill to Profile: adds this particular skill to your profile
* Back: Goes back to the previous screen

## Trade Request
<img src="https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/TradeRequest.png" width="250">

Text View: 
* Friend Name: The user that you are trading with
* Trade Details: Shows what skills are being offered in the trade 

Text Field:
* Trade Notes: A small note given by the initiator of the trade to the recipient 

Buttons:
* Accept Request: Accept a request that has been given to you. Or, if you are the initiator of the trade, send the trade to your recipient
* Edit Request or Counter Request: If you are the initiator, you will have the 'Edit Request' button to change your request. If you are the recipient of the trade you will see the 'Counter Request' button to alter the trade
* Delete Request: Delete a trade request

## Trade: Edit Trade Request
<img src="https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/EditTradeRequest.png" width="250">

Text View:
* Friend Name: The user you are trading with
* Trade Details: Shows what skills are being offered in the trade 

Text Field:
* Trade Notes: A small note given by the initiator of the trade to the recipient 

Check box:
* Skills from original offer: Allows you to choose which skills to delete
* Skills from counter/edited offer: Choose which skills you wish to delete

Buttons:
* Add Skill: shows you a different screen with a list of skills to add to the request
* Delete Skill: Removes skills with marked check boxes from the trade request
* Finish: Sends the trade request to the recipient

## User Profile
<img src="https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/UserInventory.png" width="250">

Picture:
* User Icon: A user's chosen avatar to represent them in the applications

Text View:
* Username: The user's name that they are using to represent them in the application. Can be the original username they use on sign up or a nickname
* User's Personal Description: A short summary of the user

Buttons:
* Add Friend: Sends the user a friend request. You must be someone's friend in order to trade with them. This button changes to "Remove Friend" once you are already friends with them
* Skill Inventory: Pressing this button takes you to the "User's Inventory" screen
* Block User: blocks the user from seeing your profile or making trades with you
* Start Trade: Begin a trade request with this user. Takes you to the "Trade Request" screen 

## User Inventory
<img src="https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/UserInventory.png" width="250">

Picture:
* User Icon: A user's chosen avatar to represent them in the applications

Text View:
* User's Inventory: The user's name and 'Inventory' to show whose inventory you are looking at

Text Field:
* Textual Query: Filter the results of a user's inventory by a specific word

Buttons:
* 0-n Skill list: Shows a scroll-able list of a user's offered skills
* Scroll bar
* Search: Filters a user's inventory by given textual query
* Arrow Button: Shows a list of categories to choose from to filter a user's inventory
* Make a Trade: Pressing this button takes you to the "Trade Request Screen"

## User's List of Skills
<img src="https://github.com/CMPUT301F15T15/Team15Alpha/blob/master/docs/UI-Mockups/UserSkillLIst.png" width="250">

Different from the User's Inventory screen. This screen is used for either trade requests or for a user to edit their own inventory 

Picture:
* User Icon: A user's chosen avatar to represent them in the applications

Text View:
* User's List of Skills: The user's name and "List of skills" title

Check Boxes:
* 0-n Skills: Can select multiple skills. If this is a user editing their own skill list, then there will be a delete button

Buttons:
* Scrollbar
* Add skill: add checked skill to a trade agreement or, if nothing is checked, go to a list of available skills to add to their inventory.
* Back: Goes back to the previous screen.