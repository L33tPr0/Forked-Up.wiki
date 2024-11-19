# User Functionality

### Signup/Login
As a user, I want to have the choice of creating an account or signing in with an existing account to access the application.
- On the landing page, the user will see a two buttons, one to Log in and one to Sign up.
    - Clicking the login button will render a form the user will fill out with their username and password, along with a submit button.
    - Clicking the sign up button will render a form the user will fill out with their username, password, and email, along with a submit button.
    - On the successful submission of either the log in or the signup form, the user will be taken to the main page of the site.

### Demo User
As a user, I want to have the option of neither creating an account nor signing in with an existing account to access the application.
- On the landing page, the user will see a hyperlink under the log in and sign up buttons that reads "Log In as Demo User".
    - Clicking the hyperlink will log in the user as a demo user and take them to the main page of the site.

# Inventory Management

### View inventory.
As a user, I'd like to be able to see all the ingredients in the restaurant's inventory.
- On the main page of the site, the user will be presented with a list of kitchen staples (butter, flour, eggs, salt, sugar) and various buttons that alter its presentation.

### Add to the inventory.
As a user, I want to be able to add various ingredients to the restaurant's inventory.
- On the main page of the site, an icon will be presented that, when clicked, creates a new record at the top of the list to fill with various data.
    - This data includes the name of the new ingredient, the price per unit, the quantity on hand, and a toggle switch for auto shipment.

### Edit the inventory.
As a user, I want to be able to edit an existing entry in the restaurant's inventory.
-  On the main page of the side, the user will see an edit button associated will each ingredient entry.
    - Clicking this button will render form inputs in place of the text fields that were previously there, along with a save button that when clicked, will update the entry.

### Delete from the inventory.
As a user, I want to be able to delete unwanted ingredients from the restaurant's inventory.
-  On the main page of the site, the user will see a trash button associated with each inventory entry.
   - Clicking this button will first display a confirmation message, then if accepted, will delete the entry from the restaurant's inventory.

# Menu Management.

### View Menu
As a user, I want to be able to see the menu belonging to each restaurant I own.
-  On the menus page of the site, the user will be displayed with each menu that belongs to each restaurant.
    - Clicking a given menu will take the user to the menu items page associated with that menu.

### Add to a menu
As a user, I want to be able to add a menu item to a menu that belongs to a restaurant I own.
-  On the menu item's page of the site, the user will have the option to create a menu item if that menu belongs to a restaurant they own and add it to the list of menu items.
    - Clicking the "Add an item" button will display a form that the user can add any number of ingredients to.
    - Once the user is satisfied with the mass of ingredients, they can add it to the menu as a menu item.

### Edit a menu
As a user, I want to be able to edit a specific item on a menu that belongs to a restaurant I own.
- On the menu item's page of the site, the user will have an edit button displayed for a menu entry if that menu entry is associated with a menu that belongs to a restaurant they own.
    - Clicking the edit button will create a pre-populated form of all the various ingredients that make up the menu item.
    - Each ingredient in the menu item will additionally have a save button rendered after any edit to the item is made.

### Delete from a menu
As a user, I want to be able to delete a specific item on a menu that belongs to a restaurant I own.
- On the menu item's page of the site, the user will have a trash button displayed for a menu entry if that menu entry is associated with a menu that belongs to a restaurant they own.
   - Clicking the trash button will first render a confirmation message, then if confirmation was given, the menu item and its associated ingredients, will be deleted from the menu.
