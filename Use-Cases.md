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
|actors|user|
|Description|A user adds a new miniature to their wishlist or collection.|
|Precondition|The user is authenticated.|
|Postcondition|The new miniature is displayed either in their miniature collection (E3) or their wishlist (E5) and can be added to projects (E4)|
|Main scenario|<ul><li>user clicks on "add miniature"</li><li>user enters a miniature name</li><li>user enters a buying date</li><li>user enters a price</li><li>user enters a description (optional)</li><li>user selects a category (optional)</li><li>user selects one of multiple labels (optional)</li><li>user selects a project the miniature belongs to (optional)</li><li>user chooses a readiness state</li><li>user clicks on "save"</li><li>user is redirected to their previous page</li></ul>|
|Alternative scenario|the miniature is not yet bought and should go to the wishlist<ul><li>user clicks on "add miniature"</li><li>user enters a miniature name</li><li>user toggles "wishlist miniature"</li><li>user enters a description (optional)</li><li>user selects a category (optional)</li><li>user selects one of multiple labels (optional)</li><li>user selects a project the miniature belongs to (optional)</li><li>user clicks on "save to wishlist"</li><li>user is redirected to their previous page</li></ul>|
|Related Use Cases|-|


|Use Case|Adding a box of miniatures|
|---|---|
|ID|W5|
|actors|user|
|Description|a user adds a box of miniatures|
|Precondition|user is authenticated|
|Postcondition|the contents of the box are displayed in the miniatures list (E3)|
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


|Use Case|Choosing a category template|
|---|---|
|ID|W8|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Adding a new category|
|---|---|
|ID|W9|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Choosing a Label template|
|---|---|
|ID|W10|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Adding a new label|
|---|---|
|ID|W11|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Deleting a category|
|---|---|
|ID|W12|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Deleting a label|
|---|---|
|ID|W13|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Deleting a project|
|---|---|
|ID|W14|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Changing a miniature's state|
|---|---|
|ID|W15|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Adding a label to a miniature|
|---|---|
|ID|W16|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Adding a miniature to a project|
|---|---|
|ID|W17|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Removing a miniature from a project|
|---|---|
|ID|W18|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Adding a miniature to a category|
|---|---|
|ID|W19|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|

|Use Case|Removing a miniature from a category|
|---|---|
|ID|W20|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|

|Use Case|Adding a material to a project|
|---|---|
|ID|W21|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Removing a material from a project|
|---|---|
|ID|W22|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Adding a miniature to the wishlist|
|---|---|
|ID|W23|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Transforming a wishlisted miniature to a bought miniature|
|---|---|
|ID|W24|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Adding a box to the wishlist|
|---|---|
|ID|W25|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Tranforming a wishlisted box to a bought box|
|---|---|
|ID|W26|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Removing a miniature from the wishlist|
|---|---|
|ID|W27|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Removing a box from the wishlist|
|---|---|
|ID|W28|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Viewing a project|
|---|---|
|ID|W29|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Filter miniatures using categories|
|---|---|
|ID|W30|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Filter miniatures using labels|
|---|---|
|ID|W31|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Filter for wishlisted miniatures|
|---|---|
|ID|W32|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Filter for bought miniatures|
|---|---|
|ID|W33|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Filter miniatures by state|
|---|---|
|ID|W34|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|View all miniatures|
|---|---|
|ID|W35|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|View all materials|
|---|---|
|ID|W36|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|View statistics|
|---|---|
|ID|W37|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Change username|
|---|---|
|ID|W38|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Change password|
|---|---|
|ID|W39|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Change email-address|
|---|---|
|ID|W40|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|


|Use Case|Delete account|
|---|---|
|ID|W41|
|actors|<actors>|
|Description|<description>|
|Precondition|<precondition>|
|Postcondition|<postcondition>|
|Main scenario|<main scenario>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|<rel uc>|