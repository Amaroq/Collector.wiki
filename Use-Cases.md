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
|Postcondition|The new miniature is displayed either in their miniature collection (E3), their wishlist (E5) and in all assigned projects (E4)|
|Main scenario|<ul><li>user clicks on "add miniature"</li><li>user enters a miniature name</li><li>user enters a buying date</li><li>user enters a price</li><li>user enters a description (optional)</li><li>user selects a category (optional)</li><li>user selects one of multiple labels (optional)</li><li>user selects a project the miniature belongs to (optional)</li><li>user chooses a readiness state</li><li>user clicks on "save"</li><li>user is redirected to their previous page</li></ul>|
|Alternative scenario|the miniature is not yet bought and should go to the wishlist<ul><li>user clicks on "add miniature"</li><li>user enters a miniature name</li><li>user toggles "wishlist miniature"</li><li>user enters a description (optional)</li><li>user selects a category (optional)</li><li>user selects one of multiple labels (optional)</li><li>user selects a project the miniature belongs to (optional)</li><li>user clicks on "save to wishlist"</li><li>user is redirected to their previous page</li></ul>|
|Related Use Cases|-|


|Use Case|Adding a box of miniatures|
|---|---|
|ID|W5|
|actors|user|
|Description|a user adds a box of miniatures|
|Precondition|user is authenticated|
|Postcondition|the contents of the box are displayed in the miniatures list (E3) and all assigned projects (E4)|
|Main scenario|<ul><li>user clicks on "add box"</li><li>user enters the names of miniatures</li><li>user enters the number of miniatures the box contains for each miniature</li><li>user enters the price of the box</li><li>user enters a description of the box (optional)</li><li>user selects a category (optional)</li><li>user selects one or multiple labels (optional)</li><li>user selects a project the box belongs to (optional)</li><li>user clicks on "save"</li></li>user is redirected to the miniatures page (E3)</ul>|
|Alternative scenario|the price of each miniature in the box is not supposed to be automatically calculated but instead entered manually<ul><li>user does not specify a price for the box, instead toggles "enter price manually"</li><li>for each miniature-entry a new field "individual price" appears</li><li>user enters price for each miniature</li><li>the price field of the box displays the sum of all individual miniature prices</li><li>continue as stated in main scenario</ul>|
|Related Use Cases|W4|


|Use Case|Adding a new material|
|---|---|
|ID|W6|
|actors|user|
|Description|The user adds a new material to their collection.|
|Precondition|User is authenticated.|
|Postcondition|The new material is displayed in the materialslist (E7) and all assigned projects (E4)|
|Main scenario|<ul><li>user clicks on "new material"</li><li>user enters the material's name, date acquired, type (optional) and producer (optional)</li><li>user selects project (optional)</li><li>user clicks on "save"</li><li>user is redirected to their previous page</li></ul>|
|Alternative scenario|the material is not yet bought and instead is supposed to go to the wishlist<ul><li>user doesn't enter an acquired-date</li><li>the user toggles "add to wishlist"</li><li>proceed as stated above</li></ul>|
|Related Use Cases|-|


|Use Case|Adding a new project|
|---|---|
|ID|W7|
|actors|user|
|Description|user adds a new project|
|Precondition|user is authenticated.|
|Postcondition|the new project is available in the projects page (E4) and miniatures as well as materials can be added to it|
|Main scenario|<ul><li>user clicks on "new project"</li><li>user enters a name of the project</li><li>user enters a description of the project (optional)</li><li>user enters a deadline (optional)</li><li>user clicks on "add miniatures"</li><li>a list of all miniatures not yet assigned to any project is displayed</li><li>user can add a miniature to the new project by clicking on the "+"-symbol on the right side of the list-entries</li><li>user clicks on "add materials"</li><li>a list of all materials is displayed</li><li>user can add materials to the project by clicking on the "+"-symbol on the right side of each list-entry</li><li>user clicks on "next"</li><li>an overview over the new project's details is displayed, including all added miniatures and materials</li><li>user clicks on "save project"</li></li>user is redirected to their previous page</li></ul>|
|Alternative scenario|in both the adding-miniatures step and the adding-materials step the user may choose to add a new miniature or material, in which case they are redirected to the appropriate side and the current progress of adding a new progress is saved for later. After miniatures and materials are added, the user is redirected to where they were in the progress of adding a new project.|
|Related Use Cases|W4, W6|


|Use Case|Choosing a category template|
|---|---|
|ID|W8|
|actors|user|
|Description|the user chooses a category template|
|Precondition|user is authenticated.|
|Postcondition|the user can use all categories from the selected template and apply them to their miniatures|
|Main scenario|<ul><li>the user clicks on "select category template"</li><li>the user is presented with multiple options for categories</li><li>the user clicks on the required category template</li><li>user clicks on "use category template"</li><li>user is redirected to their previous page</li>|
|Alternative scenario|In case the user already has different categories applied to their miniatures, a warning is displayed, stating that if they choose a new category template, all categories assigned to their miniatures will be removed.|
|Related Use Cases|W10|


|Use Case|Adding a new category|
|---|---|
|ID|W9|
|actors|user|
|Description|A user adds a new category|
|Precondition|user is authenticated|
|Postcondition|the new category can be applied to miniatures and used for filtering the miniature page (E3) and wishlist page (E5)|
|Main scenario|<ul><li>user clicks on "new category"</li><li>user enters a name for the category</li><li>user clicks on "save"</li><li>user is redirected to their previous page</li></ul>|
|Alternative scenario|In case, the category name is already chosen, the user is prompted to enter a different category name.|
|Related Use Cases|W4, W5|


|Use Case|Choosing a Label template|
|---|---|
|ID|W10|
|actors|user|
|Description|user chooses a label template|
|Precondition|user is authenticated|
|Postcondition|The new labels can be added to miniatures and used in the process of adding new miniatures or boxes.|
|Main scenario|analogously to W8|
|Alternative scenario|analogously to W8|
|Related Use Cases|W5, W4, W8|


|Use Case|Adding a new label|
|---|---|
|ID|W11|
|actors|user|
|Description|a user adds a new label that can be assigned to miniatures|
|Precondition|user is authenticated. The number of labels the user has created does not exceed 20|
|Postcondition|The new label can be added to miniatures and be used in the process of adding new miniatures or boxes.|
|Main scenario|<ul><li>user enters a label-name to the text field in the label list window</li><li>user submits the label by clicking the "+"-button</li><li>the label is automatically assigned to whereever the label adding-process was started</li></ul>|
|Alternative scenario|In case the user already has 20 labels a warning is displayed that they reached the maximum number of labels and can not create more.|
|Related Use Cases|W4, W5|

> As labels should be able to be added quickly, the list of labels is always displayed in a popup-window. For each label there is always an "x"-symbol present, that can be used to quickly delete the label. Analogously in this popup-window there is always a textbar present to quickly add a new label.

|Use Case|Deleting a category|
|---|---|
|ID|W12|
|actors|user|
|Description|the user deletes a category.|
|Precondition|user is authenticated and the category to be deleted exists.|
|Postcondition|the category is removed from the database. All miniatures that were previously assigned to this category instead are not assigned to any category anymore.|
|Main scenario|<ul><li>user is on the userdetails page (E2)</li><li>user clicks on "edit categories"</li><li>a list of all categories is displayed</li><li>user may select one or more categories from this list</li><li>user clicks on "remove categories"</li><li>user is prompted with a warning detailing the result of this action</li><li>user clicks on "delete category"</li><li>user is redirected to the previous page</li></ul>|
|Alternative scenario|The user may abort the deletion-process by clicking on "cancel" when prompted to affirm the deletion. If the user chooses to do so, nothing happens.|
|Related Use Cases|-|


|Use Case|Deleting a label|
|---|---|
|ID|W13|
|actors|user|
|Description|user can delete a label|
|Precondition|user is authenticated|
|Postcondition|no miniature is assigned this label anymore and the label is removed from the database|
|Main scenario|<ul><li>user clicks on the "x"-symbol next to a label</li><li>the label is not displayed in the label list anymore</li></ul>|
|Alternative scenario|If the label is assigned to at least one miniature, a warning is displayed detailing the consequences of this action. Users have to confirm the deletion of this label in a popup window. They may always choose to not delete the label and go back using the "cancel" button|
|Related Use Cases|W4, W5|


|Use Case|Deleting a project|
|---|---|
|ID|W14|
|actors|user|
|Description|the user deletes a project.|
|Precondition|user is authenticated and the project the user wants to delete exists and belongs to the user. The user is in the projects page (E4) and is viewing a project.|
|Postcondition|the project is not displayed in the project-list and miniatures as well as materials cannot be added to this project. The project is deleted from the database|
|Main scenario|<ul>|
|Alternative scenario|<alt scenario>|
|Related Use Cases|W29|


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