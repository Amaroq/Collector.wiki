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
|Main scenario|<ul><li>user clicks on "sign up" button</li><li>user is prompted to enter their email-address, username and password</li><li>user clicks on "register" button</li></ul>|
|Alternative scenario|The chosen username is already in use by another user -> the user cannot complete the registration process and is promoted to choose another username.|
|Related Use Cases|W2|


|Use Case|User Login|
|---|---|
|ID|W2|
|actors|User|
|Description|a user uses their specified account information to log into their account.|
|Precondition|the user is not yet authenticated|
|Postcondition|the user is authenticated|
|Main scenario|<ul><li>user clicks on the "login" button</li><li>user enters their username and password</li><li>user click on "login"button</li></ul>|
|Alternative scenario|username and/or password are wrong. In this case, either field is highlighted and the user is promted to try again with different login information. The user may choose to click on the "forgot password" button.|
|Related Use Cases|W3|


|Use Case|Forgot Password|
|---|---|
|ID|W3|
|actors|User|
|Description|The user has forgotten their account information and needs to set a new password.|
|Precondition|An account exists for a given email-address.|
|Postcondition|The user has set a new password which they can use to login to the system.|
|Main scenario|<ul><li> user clicks on the "forgot password"-option that is displayed during the login process</li><li>user enters the email-address associated with their account (1)</li><li>the system sends an email to the user's email-adress containing their username and a link to reset their password</li><li>the user enters their new password into two separate fields</li><li>user clicks on "set new password"</li><li>if the passwords in both fields are equal, the system sets the user's password to the newly specified one (2)</li><li>the user is forwarded to the login screen and can proceed to login with their new password</li></ul>|
|Alternative scenario|(1)<ul><li>the entered email-address doesn't match any account -> no email is sent</li><li>setting a new password will not be possible without an associated email-address</li></ul>(2) the passwords don't match<ul><li>user is prompted to re-enter their new password in both fields</li><li>user may choose to display the entered passwords in real text</li><li>user clicks on "set new password"</li><li>if the passwords in both fields are equal, the system sets the user's password to the newly specified one</li><li>user is forwarded to the login screen and can proceed to login with their new password</li></ul>|
|Related Use Cases|W2|


|Use Case|Adding a new miniature|
|---|---|
|ID|W4|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Adding a box of miniatures|
|---|---|
|ID|W5|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Adding a new material|
|---|---|
|ID|W6|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Adding a new project|
|---|---|
|ID|W7|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|
