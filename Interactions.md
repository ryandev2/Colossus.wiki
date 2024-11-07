This guide will show you how to create and handle interactions (excluding commands).

# Table of Contents
- [Creating Buttons](#creating-buttons)
- [Listening to Buttons](#listening-to-buttons)
- [Creating Select Menus](#creating-select-menus)
- [Listening to Select Menus](#listening-to-select-menus)
- [Using Modals](#using-modals)
- [Using InteractionMenus](#using-interactionmenus)

# Creating Buttons

In Colossus, buttons are created using the `BaseButton` class. There are several way to instantiate a button:

- **new BaseButton(button)** 
Creates a simple button with no functionality. Useful for e.g. link buttons.  
  - <ins>Button button</ins> = A JDA Button object. Refer to JDA documentation for more info. Example: `Button.secondary("createticket", "Create Ticket")`  

- **new BaseButton(button, onClick)**  
Creates a button with a consumer. Anyone who can see this button, can use it.  
  - `Button button` = A JDA Button object  
  - `CommandConsumer<ButtonClickEvent> onClick` = The code to execute incase the button is clicked, with the click event (subclass of RepliableEvent) provided as parameter. Example: `event -> event.reply("Clicked!")`  

> **Hint**
> You can throw `CommandException`s inside of `CommandPredicate` and `CommandConsumer`, and Colossus will return an error embed to the user.  

- **BaseButton.predicate(predicate, ifFalse, button, onClick)**
Creates a button which can only be executed if the provided predicate returns true.  
  - `CommandPredicate<ButtonClickEvent> predicate` - The predicate to check.  
  - `CommandConsumer<ButtonClickEvent> ifFalse` - The code to execute incase the button is clicked and the predicate returns false.  
  - `Button button` - A JDA Button object
  - `CommandConsumer<ButtonClickEvent> onClick` - The code to execute incase the button is clicked and the predicate returns true.  

- **BaseButton.user(userId, button, onClick)**
Creates a button which can only be used by a specific user, otherwise returns an error message indicating they are not allowed to use this button.
  - `Long userId` - The ID of the user which may use this button  
  - `Button button` - A JDA Button object
  - `CommandConsumer<ButtonClickEvent> onClick` - The code to execute incase the button is clicked and the executing user's ID matches `userId`.  

- **BaseButton.group(userIds, button, onClick)**
Creates a button which can only be used by a specific few users, otherwise returns an error message indicating they are not allowed to use this button.
  - `Long[] userIds` - The IDs of the users who may use this button
  - `Button button` - A JDA Button object
  - `CommandConsumer<ButtonClickEvent> onClick` - The code to execute incase the button is clicked and the executing user's ID is inside `userIds`.

