# Use-Case-Diagram

|Use Case|Name|
|---|---|
|ID|<id>|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|User Registration|
|---|---|
|ID|W1|
|actors|User|
|Description|A new user creates an account.|
|Precondition|-|
|Postcondition|The user can use their specified account information and password to log in.|
|Main scenario|
* user clicks on "sign up" button
* user is prompted to enter their email-address, username and password
* user clicks on "register" button
|
|Alternative scenario|The chosen username is already in use by another user -> the user cannot complete the registration process and is promoted to choose another username.|
|Related Use Cases|W2|


|Use Case|User Login|
|---|---|
|ID|W2|
|actors|User|
|Description|a user uses their specified account information to log into their account.|
|Precondition|the user is not yet authenticated|
|Postcondition|the user is authenticated|
|Main scenario|
* user clicks on the "login" button
* user enters their username and password
* user click on "login" button|
|Alternative scenario|username and/or password are wrong. In this case, either field is highlighted and the user is promted to try again with different login information. The user may choose to click on the "forgot password" button.|
|Related Use Cases|W3|


|Use Case|Forgot Password|
|---|---|
|ID|W3|
|actors|User|
|Description|The user has forgotten their account information and needs to set a new password.|
|Precondition|An account exists for a given email-address.|
|Postcondition|The user has set a new password which they can use to login to the system.|
|Main scenario|
* user clicks on the "forgot password"-option that is displayed during the login process
* user enters the email-address associated with their account (1)
* the system sends an email to the user's email-adress containing their username and a link to reset their password
* the user enters their new password into two separate fields
* user clicks on "set new password"
* if the passwords in both fields are equal, the system sets the user's password to the newly specified one (2)
* the user is forwarded to the login screen and can proceed to login with their new password|
|Alternative scenario|
(1)
* the entered email-address doesn't match any account -> no email is sent
* setting a new password will not be possible without an associated email-address
\
(2)
* the passwords don't match
* user is prompted to re-enter their new password in both fields
* user may choose to display the entered passwords in real text
* user clicks on "set new password"
* if the passwords in both fields are equal, the system sets the user's password to the newly specified one 
* user is forwarded to the login screen and can proceed to login with their new password|
|Related Use Cases|W2|