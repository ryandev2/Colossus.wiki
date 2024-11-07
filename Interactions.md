This guide will show you how to create and handle interactions (excluding commands).

# Table of Contents
- [Creating Buttons](#creating-buttons)
- [Listening to Buttons](#listening-to-buttons)
  - [Listening to buttons using PresetBuilder](#listening-to-buttons-using-presetbuilder)
  - [Listening to buttons using @ButtonListener](#listening-to-buttons-using-buttonlistener)
- [Creating Select Menus](#creating-select-menus)
- [Listening to Select Menus](#listening-to-select-menus)
- [Using Modals](#using-modals)
- [Using InteractionMenus](#using-interactionmenus)

# Creating Buttons

In Colossus, buttons are created using the `BaseButton` class. There are several way to instantiate a button:

- **<ins>new BaseButton(button)</ins>**  
  Creates a simple button with no functionality. Useful for e.g. link buttons.
    - **`Button` button** - A JDA Button object. Refer to JDA documentation for more info. Example: `Button.secondary("createticket", "Create Ticket")`

- **<ins>new BaseButton(button, onClick)</ins>**  
  Creates a button with a consumer. Anyone who can see this button, can use it.
    - **`Button` button** - A JDA Button object.
    - **`CommandConsumer<ButtonClickEvent>` onClick** - The code to execute incase the button is clicked, with the click event (subclass of RepliableEvent) provided as parameter. Example: `event -> event.reply("Clicked!")`

- **<ins>BaseButton.predicate(predicate, ifFalse, button, onClick)</ins>**  
  Creates a button which can only be executed if the provided predicate returns true.
    - **`CommandPredicate<ButtonClickEvent>` predicate** - The predicate to check. Example: `event -> event.getMember().isOwner()`
    - **`CommandConsumer<ButtonClickEvent>` ifFalse** - The code to execute incase the button is clicked and the predicate returns false.
    - **`Button` button** - A JDA Button object.
    - **`CommandConsumer<ButtonClickEvent>` onClick** - The code to execute incase the button is clicked and the predicate returns true.

- **<ins>BaseButton.user(userId, button, onClick)</ins>**  
  Creates a button which can only be used by a specific user, otherwise returns an error message indicating they are not allowed to use this button.
    - **`Long` userId** - The ID of the user which may use this button
    - **`Button` button** - A JDA Button object
    - **`CommandConsumer<ButtonClickEvent>` onClick** - The code to execute incase the button is clicked and the executing user's ID matches `userId`.

- **<ins>BaseButton.group(userIds, button, onClick)</ins>**  
  Creates a button which can only be used by a specific few users, otherwise returns an error message indicating they are not allowed to use this button.
    - **`Long[]` userIds** - The IDs of the users who may use this button
    - **`Button` button** - A JDA Button object
    - **`CommandConsumer<ButtonClickEvent>` onClick** - The code to execute incase the button is clicked and the executing user's ID is inside `userIds`.  
  
> **Hint**  
> You can throw `CommandException`s inside of `CommandPredicate` and `CommandConsumer`, and Colossus will return an error embed to the user.

# Listening to Buttons

There are several ways to listen to buttons. The easiest way is to use the `PresetBuilder`, which will register listeners automatically.  

## Listening to buttons using PresetBuilder

You can add buttons to a `PresetBuilder` using the `PresetBuilder#addButtons(BaseButton...)` method.  

A call to this method will create a `ButtonRow`, which is a row of buttons. A row of buttons can contain up to 5 buttons.
If you provide more than 5 buttons, multiple rows of buttons will be created.  

Once you reply to a `RepliableEvent` using a `PresetBuilder`, listeners for the buttons will be automatically registered.
If, for some reason, you do not have access to a `RepliableEvent` object, you can use the `PresetBuilder#addComponentRowListeners` method to register the listeners manually.

Example:
```java
BaseButton button = new BaseButton(
    Button.primary("test", "Test"), // create a button with ID "test" and label "Test"
    clickEvent -> clickEvent.reply("Clicked!", true) // reply "Clicked!" in an ephemeral message to users who click the button
);
PresetBuilder pb = new PresetBuilder()
    .setTitle("Buttons")
    .setDescription("Click the button below!")
    .addButtons(button); // add the button to a PresetBuilder
event.reply(pb); // reply to the RepliableEvent with this PresetBuilder
```
Result:  
![image](https://github.com/user-attachments/assets/90d154c5-d20f-4b3f-bd78-d4f8338b01e5)

**Please note:** Buttons registered this way will stop working after a bot restart.
They will also be destroyed after 24 hours by default. This time period can be modified using `ColossusBuilder#setDefaultComponentListenerExpirationTime`.  

If you want to listen to buttons permanently, please keep reading:

## Listening to buttons using @ButtonListener

There are **two key differences** between this approach and the approach described above:
1. These listeners will be registered permanently, even after a bot restart.
2. These listeners are ***not*** bound to a specific instance of a message, the other approach is. This means that any button with the provided ID will execute the given code.

To start listening, you need to create a **static method** annotated with `@ButtonListener` and precisely one parameter of type `ButtonClickEvent`.
This method may live in <ins>any class</ins>.  
The method body will be executed immediately after a button with the provided ID is clicked.  

The listener will be automatically registered using `ColossusBuilder#scanPackage`.

Example:
```java
@Override
public void run(SlashCommandEvent event) throws CommandException {
  PresetBuilder pb = new PresetBuilder()
          .setTitle("Manage Ticket")
          .setDescription("Use the buttons below to manage your ticket.")
          .addButtons(Button.danger("close", "Close Ticket")); // add the button to a PresetBuilder
  event.reply(pb);
}

@ButtonListener("close")
private static void onCloseButtonClick(ButtonClickEvent event) {
    event.reply("Ticket closed", true);
}
```
Result:  
![image](https://github.com/user-attachments/assets/55ca141d-4df9-4464-8542-b186ba712640)

Instead of checking if the button ID *exactly matches*, you may also choose to check if the button ID *starts with* a certain string.
This functionality can be enabled using the `startsWith` parameter inside the `@ButtonListener` annotation.  

This feature may be useful for storing data like IDs, primary/foreign keys, etc. inside of button IDs.

Example:
```java
    @Override
    public void run(SlashCommandEvent event) throws CommandException {
        PresetBuilder pb = new PresetBuilder()
            .setTitle("Manage Ticket")
            .setDescription("Use the buttons below to manage your ticket.")
            .addButtons(Button.danger("close-"+event.getUser().getId(), "Close Ticket"));
        event.reply(pb);
    }

    @ButtonListener(value = "close-", startsWith = true)
    private static void onCloseButtonClick(ButtonClickEvent event) {
        String userId = event.getButtonId().split("-")[1];
        event.reply("Ticket closed for user <@"+userId+">", true);
    }
```
Result:  
![image](https://github.com/user-attachments/assets/e85d5228-8845-42c3-abcf-356f08e3d7f4)

# Creating Select Menus

# Listening to Select Menus

# Using Modals

# Using InteractionMenus