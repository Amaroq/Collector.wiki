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
|Related Use Cases|W4, W5, W16|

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
|Related Use Cases|W4, W5, W16|


|Use Case|Deleting a project|
|---|---|
|ID|W14|
|actors|user|
|Description|the user deletes a project.|
|Precondition|user is authenticated and the project the user wants to delete exists and belongs to the user. The user is in the projects page (E4) and is viewing a project.|
|Postcondition|the project is not displayed in the project-list and miniatures as well as materials cannot be added to this project. The project is deleted from the database. Miniatures and materials that were previously assigned to this project are not assigned to this project anymore.|
|Main scenario|<ul><li>user clicks on "delete project"</li><li>user is prompted with a warning detailing the consequences of this action</li><li>user confirms the deletion process by clicking on "delete"</li><li>user is redirected to the projects page (E4)</li></ul>|
|Alternative scenario|user can choose to not delete the project by clicking "cancel" when prompted to confirm the deletion process.|
|Related Use Cases|W29|

|Use Case|Changing a miniature's state|
|---|---|
|ID|W15|
|actors|user|
|Description|the user changes the state (refering to the readiness-state of a miniature). Possible states are: "unbuilt", "built", "primed", "painted", "based", "finished"|
|Precondition|user is authenticated and the miniature belongs to the user|
|Postcondition|the status of the miniature is changed to the selected status.|
|Main scenario|<ul><li>user clicks on the status of a miniature</li><li>a menu appears in which all possible states are listed</li><li>user clicks on the appropriate state</li><li>the popup closes</li></ul>|
|Alternative scenario|-|
|Related Use Cases|-|


|Use Case|Adding a label to a miniature|
|---|---|
|ID|W16|
|actors|user|
|Description|a user adds a label to a miniature|
|Precondition|the user is authenticated and label and miniature belong to the user|
|Postcondition|the miniature is now assigned the appropriate label. The miniature is now displayed when filtering for that label.|
|Main scenario|<ul><li>user clicks on the label field</li><li>a list of labels is displayed</li><li>the user clicks on the appropriate label</li><li>the list of labels is no longer displayed</li></ul>|
|Alternative scenario|the user may choose to add or remove labels as detailed in W11 and W13.|
|Related Use Cases|W4, W5, W11, W13|


|Use Case|Adding a miniature to a project|
|---|---|
|ID|W17|
|actors|user|
|Description|The user adds a miniature to an existing project from the project page (E4) while viewing a project.|
|Precondition|The user is authenticated and the project belongs to the user.|
|Postcondition|The newly added miniature(s) are displayed in the project details. The newly added miniature(s) cannot be added to any further projects.|
|Main scenario|<ul><li>user clicks on "add miniatures"</li><li>user is presented with a list of available miniatures</li><li>user clicks on the "+"-symbol on the right side of each miniature list entry</li><li>user clicks on "add miniatures"</li><li>user is redirected to the project details page (E4).|
|Alternative scenario|-|
|Related Use Cases|W7|


|Use Case|Removing a miniature from a project|
|---|---|
|ID|W18|
|actors|user|
|Description|The user removes a miniature from a project.|
|Precondition|The user is authenticated, project and miniature belong to the user. The user is currently on the projects page (E4), viewing project details.|
|Postcondition|The miniature is no longer assigned to that project and can be added to any other project.|
|Main scenario|<ul><li>user clicks on the "x"-symbol on the right side of each miniature list entry</li><li>the entry in the miniature list is now displayed differntly to mark it's deletion from the project</li><li>user may choose to remove more miniatures the same way</li><li>user clicks on "save"</li><li>the miniatures are not displayed in the list anymore</li></ul>|
|Alternative scenario|If the user clicked on the "x" symbol for the wrong miniature by accident, they may choose to revert the selection by clicking on the newly appeared "<-" symbol. The miniature is now displayed normally and will not be considered as to-be-removed from the project. A user may revert all changes by clicking on the "cancel" button that appears after the first change to miniatures has been made. No changes will be applied.|
|Related Use Cases|-|


|Use Case|Adding a miniature to a category|
|---|---|
|ID|W19|
|actors|user|
|Description|The user assignes a category to a miniature.|
|Precondition|The user is authenticated and category as well as miniature belong to them.|
|Postcondition|The miniature is assigned to the appropriate category and can be found using relevant filter options for that category. The miniature can not be added to any other category.|
|Main scenario|<ul><li>user clicks on the category field in the miniature list (E3)</li><li>a list of all available categories is displayed</li><li>user selects the appropriate category</li><li>user confirms the selection by clicking on "save"</li><li>the popup window closes</li></ul>|
|Alternative scenario|In case the user wants to add a new category, they may choose to "add category" in which case they are redirected to the adding a category process as detailed in W9.|
|Related Use Cases|W4, W5, W9|

|Use Case|Removing a miniature from a category|
|---|---|
|ID|W20|
|actors|user|
|Description|The user removes the assigned category from a miniature.|
|Precondition|The user is authenticated and the category and miniature belong to them. The user is in the miniatures page (E4).|
|Postcondition|The miniature is not assigned to that category anymore and can be added to a different (or the same) category.|
|Main scenario|<ul><li>user clicks on the category field of the miniature list entry</li><li>a contextmenu is displayed, showing the currently assigned category</li><li>the user clicks on the "x"-symbol next to the currently active category</li><li>the contextwindow displays a list of all available categories</li><li>user clicks on "save"</li><li>the contextmenu closes</li></ul>|
|Alternative scenario|The user may choose to assign a new category directly from this instance of the category list. If they do so, the old category is removed for this miniature and the newly selected on is assigned. Adding a new category as detailed in W9 applies here as well.|
|Related Use Cases|W9, W19|

|Use Case|Adding a material to a project|
|---|---|
|ID|W21|
|actors|user|
|Description|The user adds an existing material to an existing project.|
|Precondition|The user is authenticated and material and project belong to them.|
|Postcondition|The material is now displayed in the project details page (E4). The project is displayed in the material list for the corresponding material entry (E7).|
|Main scenario|<ul><li>user clicks on "add material"</li><li>a list of all available materials (materials not yet assigned to this project) is displayed</li><li>the user clicks on the "+"-symbol on the right side of the appropriate material list entry</li><li>the user clicks on save</li><li>user is redirected to the project details page (E4)</li></ul>|
|Alternative scenario|In case the material is already in use for another project a warning will be displayed, informing the user about the fact, the material is already in use in a different project.|
|Related Use Cases|-|


|Use Case|Removing a material from a project|
|---|---|
|ID|W22|
|actors|user|
|Description|The user removes a material from a project.|
|Precondition|The user is authenticated and material as well as project belong to them. There is at least one material assigned to the project. The user is in the project details page (E4).|
|Postcondition|The material is no longer assigned to this project. The material is not displayed in the project details page (E4), can be added again to the same project, as well as to any other project (as detailed in W21).|
|Main scenario|<ul><li>in the project details page a list of all materials assigned to this project is displayed</li><li>the user clicks on the "x"-symbol on the right side of the appropriate material list entry</li><li>the material is displayed differently to mark its removal from the project</li><li>user may choose to remove any number of materials that not exceeds the total number of materials assigned to this project</li><li>user clicks on "save"</li><li>the material list for this project changes and does not display any of the removed materials anymore</li><li>|
|Alternative scenario|If the user clicked on the "x"-symbol for the wrong material by accident, they may choose to undo that action by clicking on the "<-" button. In this case the material list entry is displayed normally and will not be considered for removal from the project as stated above.|
|Related Use Cases|W21|


|Use Case|Filter miniatures for publisher|
|---|---|
|ID|W23|
|actors|user|
|Description|The user chooses a publisher/manufacturer who's miniatures will be displayed.|
|Precondition|The user is authenticated and has miniatures in their collection (wishlisted or otherwise).|
|Postcondition|A list of miniatures of the selected publishers/manufacturers is displayed. No miniatures of any other publisher/manufacturer are displayed.|
|Main scenario|<ul><li>user is in miniatures list or wishlist (E3, E5)</li><li>user clicks on the "filter" button</li><li>user clicks on "manufacturer" dropdown menu</li><li>a list of all manufacturers of miniatures in the user's collection is displayed</li><li>user selects one or more manufacturers from this list</li><li>user clicks on "filter" button</li><li>the filter menu closes</li></ul>|
|Alternative scenario|The process of selecting a filter can always be aborted by clicking on the "cancel" button.|
|Related Use Cases|-|


|Use Case|Transforming a wishlisted miniature to a bought miniature|
|---|---|
|ID|W24|
|actors|user|
|Description|A miniature that is on the wishlist (and does not have an `acquiredDate`) is moved to the miniatures-collection.|
|Precondition|The user is authenticated and has at least one miniature on their wishlist.|
|Postcondition|The previously wishlisted miniature is now displayed as a bought miniature and can be added to projects. The date of aquiring is displayed and the `wishlisted` Boolean is set to `false`.|
|Main scenario|<ul><li>a list of all wishlisted miniatures is displayed (E5)</li><li>user uses the "bought" toggle on the right side of the wishlist list entry</li><li>user is promted to enter a date of aquiring the miniature</li><li>user clicks on save</li><li>the previously wishlisted miniature does not appear in the wishlist anymore and instead is displayed in the miniatures list (E3)</li></ul>|
|Alternative scenario|If the user enters a date in the future, a warning is displayed and the process cannot be continued. A date that is at most "today" must be entered.|
|Related Use Cases|-|


|Use Case|Deleting a miniature|
|---|---|
|ID|W25|
|actors|user|
|Description|The user removes a miniature from their collection|
|Precondition|The user is authenticated and has at least one miniature in their collection that belongs to them.|
|Postcondition|The miniature is not displayed at any point in the web application. The miniature is removed from the database and cannot be added to any project, category or other.|
|Main scenario|<ul><li>user clicks on the context menu on the left side of the miniature list entry</li><li>user clicks on "delete miniature"</li><li>user is promted with a warning detailing the consequences of this action</li><li>user clicks on "delete"</li><li>the miniature is deleted from the database and not displayed in the miniatures list (E3) or any other place anymore</li></ul>|
|Alternative scenario|The user may cancel the deletion process when promted to confirm the action by clicking on the "cancel" button.|
|Related Use Cases|-|


|Use Case|Tranforming a wishlisted box to a bought box|
|---|---|
|ID|W26|
|actors|user|
|Description|A box of miniatures that is on the wishlist (and does not have an `acquiredDate`) is moved to the miniatures-collection.|
|Precondition|The user is authenticated and has at least one box on their wishlist.|
|Postcondition|The miniatures that the box is containing are displayed on the miniatures page (E3) and not on the wishlist anymore (E5).|
|Main scenario|analogously to W24|
|Alternative scenario|-|
|Related Use Cases|W24|


|Use Case|Deleting a miniature from the wishlist|
|---|---|
|ID|W27|
|actors|user|
|Description|The user deletes a wishlisted miniature.|
|Precondition|The user is authenticated and has at least on miniature on their wishlist that belongs to them.|
|Postcondition|The wishlisted miniature is removed from the database and is not displayed in the wishlist page (E5) or any project or category it was assigned to anymore.|
|Main scenario|analogously to W25|
|Alternative scenario|analogously to W25|
|Related Use Cases|W25|


|Use Case|Removing a box from the wishlist|
|---|---|
|ID|W28|
|actors|user|
|Description|The user removes a box from their wishlist.|
|Precondition|The user is authenticated and has at least one box containing miniatures on their wishlist.|
|Postcondition|The box as well as the miniatures the box contains is not displayed in the wishlist (E5) anymore. The miniatures from that box that were assigned to any projects are not displayed in the project details page anymore (E4).|
|Main scenario|<ul><li>user filters their wishlist for the box they want to delete (W42)</li><li>user clicks on the contextmenu on the left side of the wishlist entry</li><li>user clicks on "delete box"</li><li>a warning is displayed detailing the consequences of this action</li><li>user confirms the deletion process by clicking on "delete"</li><li>user is redirected to the wishlist page (E5)</li></ul>|
|Alternative scenario|The user may choose to abort the deletion process by clicking on "cancel" when displayed with the above mentioned warning.|
|Related Use Cases|W42|


|Use Case|Viewing a project|
|---|---|
|ID|W29|
|actors|user|
|Description|The user views the details of a project, including all miniatures and materials in that project.|
|Precondition|The user is authenticated and owns at least one project.|
|Postcondition|All information about the project as well as all miniatures and materials in that project are displayed.|
|Main scenario|<ul><li>user is in the projects page (E4)</li><li>user clicks on the appropriate project's name</li><li>the project details are displayed</ul>|
|Alternative scenario|-|
|Related Use Cases|-|


|Use Case|Filter miniatures using categories|
|---|---|
|ID|W30|
|actors|user|
|Description|The user filters their miniature list page (E3) or wishlist (E5) for miniatures belonging to (a) certain category/categories.|
|Precondition|The user is authenticated and has at least one miniature in a category.|
|Postcondition|Only miniatures that belong to the selected categories are displayed.|
|Main scenario|<ul><li>user clicks on the "filter"-button</li><li>user clicks on the "category"-button</li><li>a dropdown with all categories the user owns is displayed</li><li>user clicks on one or more entries in the category-dropdown</li><li>user clicks "filter"</li><li>a list of miniatures belonging to the selected categories is displayed</li></ul>|
|Alternative scenario|The user may choose to abort the filtering process by clicking on "cancel". No filter is applied and all miniatures are displayed.|
|Related Use Cases|-|


|Use Case|Filter miniatures using labels|
|---|---|
|ID|W31|
|actors|user|
|Description|The user filters their miniature list page (E3) or wishlist page (E5) for miniatures that have one or more selected labels.|
|Precondition|The user is authenticated and has at least one label on one miniature they own.|
|Postcondition|Only miniatures that have the selected label are displayed in the miniature list page (E3) or wishlist (E5).|
|Main scenario|<ul><li>user clicks on the "filter"-button</li><li>user clicks on the "label"-button</li><li>a dropdown with all labels the user owns is displayed</li><li>user clicks on one or more entries in the label-dropdown</li><li>user clicks on "filter"</li><li>a list of miniatures that are assigned the selected labels is displayed</li></ul>|
|Alternative scenario|The user may choose to abort the filtering process by clicking on "cancel". No filter is applied and all miniatures are displayed.|
|Related Use Cases|-|


|Use Case|Filter for wishlisted miniatures|
|---|---|
|ID|W32|
|actors|user|
|Description|The user displays all miniatures on their wishlist.|
|Precondition|The user is authenticated.|
|Postcondition|All wishlisted miniatures are displayed.|
|Main scenario|<ul><li>user clicks on the "wishlist" menu item</li><li>all miniatures that have the `wishlisted` Boolean set to `true` are displayed</li></ul>|
|Alternative scenario|If the user is in the miniatures page (E3) they may choose to include wishlisted miniatures in that list. They can do so by toggling "include wishlisted miniatures" on. Wishlisted miniatures as well as bought miniatures are now displayed in the miniatures list (E3). This setting is not saved.|
|Related Use Cases|-|


|Use Case|Filter for bought miniatures|
|---|---|
|ID|W33|
|actors|user|
|Description|The user views a list of all miniatures they own.|
|Precondition|The user is authenticated.|
|Postcondition|All miniatures the user has bought (and thus have their `wishlisted` Boolean set to `false`) are displayed in the miniatures list page (E3).|
|Main scenario|<ul><li>user clicks on the "miniatures" menu item</li></ul>|
|Alternative scenario|If the user has set the "include wishlisted miniatures" toggle set to on (W32) they may choose to untoggle that option. Now only bought miniatures are displayed.|
|Related Use Cases|W32|


|Use Case|Filter miniatures by state|
|---|---|
|ID|W34|
|actors|user|
|Description|The user filters their miniature list page by a certain readiness state.|
|Precondition|The user is authenticated.|
|Postcondition|Only miniatures that have the selected state are displayed in the miniatures list page (E3).|
|Main scenario|<ul><li>user clicks on the "filter"-button</li><li>user clicks on the "state"-button</li><li>user selects one or more states by clicking on their name(s)</li><li>user clicks on "filter"</li><li>only miniatures that have the selected states are displayed</li></ul>|
|Alternative scenario|The user may choose to abort the filtering process by clicking on the "cancel"-button. No filter is applied and all miniatures are displayed.|
|Related Use Cases|-|


|Use Case|View all miniatures|
|---|---|
|ID|W35|
|actors|user|
|Description|The user displays all miniatures they own and have wishlisted in the miniatures list page (E3).|
|Precondition|The user is authenticated.|
|Postcondition|All miniatures are displayed in the list, regardless of their `wishlisted` value.|
|Main scenario|analogously to the alternative scenario detailed in W32|
|Alternative scenario|-|
|Related Use Cases|W32|


|Use Case|View all materials|
|---|---|
|ID|W36|
|actors|user|
|Description|The user views all materials they own.|
|Precondition|The user is authenticated.|
|Postcondition|All materials the user owns are displayed.|
|Main scenario|<ul><li>user clicks on the "materials" menu item</li><li>a list of all materials are displayed</li><li>wishlisted materials are marked by an "wishlist" icon</li></ul>|
|Alternative scenario|-|
|Related Use Cases|-|


|Use Case|View statistics|
|---|---|
|ID|W37|
|actors|user|
|Description|The user views statistics on their collection and projects.|
|Precondition|The user is authenticated and has miniatures in their collection.|
|Postcondition|Statistics regarding the authenticated user are displayed.|
|Main scenario|<ul><li>user clicks on their profile icon</li><li>statistics are displayed</li></ul>|
|Alternative scenario|The user may also use the "statistics" menu button to navigate to their statistics.|
|Related Use Cases|-|


|Use Case|Change username|
|---|---|
|ID|W38|
|actors|user|
|Description|The user changes their username.|
|Precondition|The user is authenticated and the value of `lastUsernameChange` is at least half a year in the past.|
|Postcondition|The username is changed in the DB. The user can use their new username to log in. The user cannot use their old username to log in.|
|Main scenario|<ul><li>user clicks on their profile icon</li><li>user clicks on the "change username" icon</li><li>a warning is displayed that they can only change their username once every 6 months</li><li>user enters their new username</li><li>user confirms the change by clicking on "change username"</li><li>an email is sent to the user's email-adress containging the old and the new username</li></ul>|
|Alternative scenario|If the user's `lastUsernameChange` value is younger than 6 months, a username change is not possible. The next possible date of changing the username will be displayed. If the new username the user chose is already in use, the user cannot change their username to that and will be prompted to select a different one. The user can choose to abort the process of changing their username by clicking on "cancel".|
|Related Use Cases|-|


|Use Case|Change password|
|---|---|
|ID|W39|
|actors|user|
|Description|The user changes their password.|
|Precondition|The user is authenticated.|
|Postcondition|The user can use their new password to login. The user can no longer use their old password to log in.|
|Main scenario|<ul><li>user clicks on their profile icon</li><li>user clicks on "change password"</li><li>user is promted to enter their old password</li><li>user is prompted to enter their new password twice in the same manner detailed during the forgot password process (W3)</li><li>user confirms the password change by clicking on "change password"</li><li>an email is sent to the user's email-adress informing them about the date and time of the password change</li></ul>|
|Alternative scenario|-|
|Related Use Cases|W3|


|Use Case|Change email-address|
|---|---|
|ID|W40|
|actors|user|
|Description|The user changes the email adress associated with their account.|
|Precondition|The user is authenticated.|
|Postcondition|The new email adress is used to sent information about their account (e.g. for requesting a new password (W3) or the username change information (W38)|
|Main scenario|<ul><li>user clicks on their profile icon</li><li>user clicks on "change email adress"</li><li>user enters the new email adress</li><li>an email is sent to the new email adress containing a confirmation link</li><li>user clicks on the link in the email</li><li>the new email adress is confirmed</li><li>user is redirected to their profile page</li></ul>|
|Alternative scenario|If the confirmation link from the email is not clicked within 15 minutes, the change will be aborted.|
|Related Use Cases|-|


|Use Case|Delete account|
|---|---|
|ID|W41|
|actors|user|
|Description|The user deletes their account.|
|Precondition|The user is authenticated.|
|Postcondition|All information about the user (their username, their password, their email adress etc.) are deleted from the database. The user can no longer sign in. All miniatures from their collection, projects, custom labels and categories etc. are deleted.|
|Main scenario|<ul><li>user clicks on their profile icon</li><li>user clicks on "delete account"</li><li>a warning detailing the consequences of their action is displayed</li><li>user confirms the action by clicking on the "delete account" button</li><li>a window is displayed, informing the user to check their email and confirm the account deletion</li><li>an email is sent to the user's email adress containing a confirmation link</li><li>user clicks on the confirmation link</li><li>user is promted to enter their username and password</li><li>user confirms the deletion by clicking on "yes, delete account"</li><li>the user is logged out and redirected to the home page</li></ul>|
|Alternative scenario|The user may choose to abort the deletion progress at any point by clicking on "cancel deletion"|
|Related Use Cases|-|

|Use Case|Viewing wishlisted boxes|
|---|---|
|ID|W42|
|actors|user|
|Description|The user views a wishlisted box|
|Precondition|The user is authenticated and has at least one box containing miniatures on their wishlist|
|Postcondition|All information about the box and its miniatures are displayed|
|Main scenario|<ul><li>user clicks on the "wishlist" menu button</li><li>a list of all wishlisted miniatures is displayed</li><li>user clicks on "show boxes"</li><li>a list of all wishlisted boxes containing miniatures is displayed</li><li>user clicks on the name of one of the wishlisted box list entries</li><li>all information about the box as well as miniatures contained in it are displayed</li></ul>|
|Alternative scenario|-|
|Related Use Cases|W43|

|Use Case|Viewing owned boxes|
|---|---|
|ID|W43|
|actors|user|
|Description|The user views a box they own|
|Precondition|The user is authenticated and owns at least one box containing miniatures|
|Postcondition|All information about the box and its miniatures are displayed|
|Main scenario|<ul><li>user clicks on "miniatures" menu button</li><li>a list of all miniatures is displayed (E3)</li><li>user clicks on "show boxes"</li><li>a list of all boxes containing miniatures is displayed</li><li>user clicks on the name of one of the boxes</li><li>all information about the box as well as miniatures contained in it are displayed</li></ul>|
|Alternative scenario|If the user toggles "include wishlisted" as detailed in W32, also wishlisted boxes are included in the list (W42)|
|Related Use Cases|W32, W42|