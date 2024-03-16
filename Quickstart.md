> [!NOTE]
> The Quickstart is supposed to give you the basic knowledge to understand and use the core functions of the program.  
> It is meant to be read from top to bottom, as it may require things explained earlier.  
> If you want to, you can skip the `[Advanced]` topics as they are not required again later in the guide.  
> Nevertheless, you will learn the full functionality by using the program.  

# Starting the Application
Double click on `OrganizationDataMangement.exe` or execute `python main.py`, depending on your type of installation, to start the application the first time.  
It will automatically open a new file so you can hop right in.  
It should look something like this:  
![Screenshot Search Tab](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/cdf95eb9-0068-4624-a957-1a3b3b2f539e)

# Example
This example will run you through the steps to create a new person, address, and organization and how to connect them in the end.  
Furthermore, it will show you the different search features and how to use them.

## General Layout
The programs layout is very simple:  
![ODM Window Explanation](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/37442a5d-25d6-47a6-85f1-d4213ba5116d)

- **Menubar**: Lets you, for example, open an existing file, create a new file, or change settings.  
- **Tabbar**: Switch between the different tabs  
- **Content**: Changes depending on the tab you're currently looking at  
- **Statusbar**: Shows status messages and file metadata  

ODM is designed to be used as a floating, vertical window.  
Anyhow, you can maximize the window, if you want to.  

## Adding a Person
Switch to the **Person** tab and click on `Add` at the bottom.  
This will open a new window:  
![Screenshot Person Edit Dialog](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/48e21054-1e90-4b6f-adca-2579f23ed7a3)

> [!TIP]
> Scroll down to see all the fields.  

Here you can enter details for the person.  
The `Entry Name`, `Note`, and `Derivatives` fields exist for the Person, Address, and Organization entries.  
You will recognize them later.  
Everything between the `Name` and `Note` field is specific to the Person.  

The only required input (same applies to Address and Organization) is the `Entry Name` (just called `Name` in Address and Organization).  
Multiple entries can have the same name, but this isn't recommended.  
If you really need to, you can add a Note to differentiate between the entries, in this case.  

The switch to the right of the fields allows you to enable or disable the specific field.
If it is enabled, you can add a text into the field.  
Clicking into a disabled field will automatically enable it.  
Disabling the switch will delete all the contents from the field.  
This switch is specifically interesting for the **Derivatives** feature, explained later.

![Screenshot Person Edit Dialog_Demo Values](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/8efdb11f-2aaf-4ee0-81aa-b2f2c17f92ff)

After entering the information, you need to click on `Save` at the bottom, which will close the window.  
> [!TIP]
> The `*` at the start of the window title indicates that there are unsaved changes.

> [!CAUTION]
> If you click on `Abort` or close the window, your changes will be gone!  

You should now see your newly created person in the table:  
![Screenshot Person Tab_Demo Values](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/151cc406-8347-43ef-a9b7-5a08f8386c7d)

The green, downward facing arrow next to `name` indicates that the table is sorted by `name` in alphabetical order.  
Clicking on `name` will reverse the order.  
Moreover, you can click on any other category to change the sorting.  

The `null` entry indicates that the field is empty.  

Clicking on an entry once will select the entry.  
Furthermore, only one entry can be selected at a time.  
While an entry is selected, the button `Edit`, `Duplicate`, and `Delete` on the bottom will become active.  
Clicking on `Edit` will open the same window as before with the stored values.  
`Duplicate` and `Delete` should be pretty self-explanatory.  

Double clicking on an entry will open it like the `Edit` button does.  

## Adding an Address
Now, switch to the `Address` tab and click on the `Add` button at the bottom, to add a new Address.  
This will open a new window which should already look very familiar.  
![Screenshot Address Edit Dialog](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/ef91e7cd-658a-416b-96b0-18e45d80b356)

The biggest difference here is the `Other` field:  
![Screenshot Address Edit Dialog_Other](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/2f5d8e6f-49e1-4de6-9564-2a82834f55af)

Clicking on `Add` will add a new other field, so you can add additional details to an address.  
Disabling a field using the switch will delete the field altogether.  
> [!IMPORTANT]
> Currently, it isn't possible to search for a value stored in a `Other` field.  

Let's create our first Address:  
![Screenshot Address Edit Dialog_Demo Values](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/44764b06-5ca7-4873-b616-976c4145ffd2)

Click on save to add the new address.  

## Adding a Organization
Switch to the `Organization` tab.  
To create a new organization, click on the `Add` button on the bottom.  
Again, a new window opens:  
![Screenshot Organization Edit Dialog](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/ca8c924c-8b13-4300-8246-18f9bc69774b)

Most of the fields should look familiar.  
The only big difference is the `Connections` field.  
This one is later used to create the links between a organization, person, and address.  
At the moment, you cannot create a new connection, because the organization has not yet been created.  
> [!IMPORTANT]
> `Connections` can only be added to an already existing organization.  
> To do that, first save the organization and then open it again, to be able to add a new connection.  
> Same applies to the `Derivatives`, which cannot be added on a not yet saved organization, person, or address, too.

Knowing this, we will first enter all the other details:  
![Screenshot Organization Edit Dialog_Demo Values_1](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/d04d0b23-b89a-4d22-a910-da0c4459b59a)

Now, click on `Save` and then open the newly created organization again by double clicking the entry.  
This time, we can click on `Add` in the `Connections` field to create a new connection.  
A new window opens looking like this:  
![Screenshot Connection Dialog](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/de85f90e-14d6-4574-bac8-9516ee8a1599)

It is prefilled with the first option.  
Nevertheless, you can use the drop-down menu to select a different combination.  
Though, in this case we only have one address and one person and therefore no other choice.  
Click on `Save` to add the new connection.  
> [!IMPORTANT]
> Every connection must be unique.  
> Therefore, the program will not let you create an already existing combination again.  
> In this case, the information field will turn red and show an error.  

> [!IMPORTANT]
> Connections are independent from the `Save` or `Abort` actions of the entry!  
> This means, that adding, modifying, or deleting a `Connection` will be applied, no matter if you save the `Organization` or not!  
> *[Same applies to derivatives]*

So far, you have created a connection between a organization, a person, and an address.  

## Saving the file
One important thing we need to do next, is saving the file.  
You can either use the `File` button found in the menubar on top or simply press `CTRL+S`.  
This will open a dialog window asking you for a place and name to store the file, if you haven't saved it yet.  
Otherwise it will overwrite the file with the new data.  

> [!TIP]
> If you're closing a file that has been stored before, it is possible to enable the `Autosave on Close` feature (enabled by default).  
> When you're trying to close a file or open another one, you can activate the feature, which will automatically save your file before opening a new one or closing the application.  
> Additionally, the activation state of the feature is permanently saved and will therefore stay activated or deactivated.  

> [!IMPORTANT]
> `Autosave on Close` is not available on newly created files. You need to save them manually first! 

> [!WARNING]
> The program will **not** automatically save the changes you did to the file on the disk.  
> It only works on a copy stored in the temporary memory.  
> Therefore, every change gets deleted after closing the program or when opening another file and not having `Autosave on Close` enabled!  
> It is therefore crucial, that you always manually save the file or use `Autosave on Close` before closing the program or opening another file!  

> [!TIP]
> If you have a file opened, that has been stored on the disk before, you can see the date and time when it has been saved the last time in the statusbar under `Saved`.  
> Right next to it, under `Created`, you can find the first time the file was saved.  

## Search
Switch to the `Search` tab to perform any kind of search.  
The top part of the screen lets you set search parameters and settings, while the lower part shows the results:  
![Search Tab Explanation](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/128999e7-9b44-4074-9d0e-f8839a6fc30a)

> [!TIP]
> The divider can be adjusted by dragging with the mouse.

> [!TIP]
> Double clicking the divider will set it back to the default position.

### Search Parameters
The upper half of the tab lets you set different search parameters.  
First, you can enter a text which should be searched for.  
> [!IMPORTANT]
> The text entered is case sensitive.  

> [!TIP]
> You don't need to press the `Enter` key or something else.  
> The results update automatically while you type or make any other changes.  

The `Search in Organization properties`, `Search in Person properties`, and `Search in Address properties` fields let you specify in which columns the text should be looked for.  
The `Select All`, `Unselect All`, and `Invert Selection` buttons can help you narrow your search down quicker.  

For example if you want to look for organization with 'My' in the name, but 'My' in other columns should be ignored, you do the following:  
1) Enter `My` in the search field on the top.  
1) In the `Search in Organization properties` field click on the `name` toggle to disable it (for now).  
1) Click on `Invert Selection` so that `name` in the organization field is the only active field.  
You should now only see the `MyShop` result (that's the only one existing right now, but you get the point).  

Apart from that, there are three more fields called `Search in Organization`, `Search in Person`, and `Search in Address`.  
These options allow you to filter for connection requirements.  
These can be applied standalone or on top of the text search explained before.  
Additionally, you can use all of the filters at once (though that wouldn't make much sense).  

For example if you want to search for all organizations that use your `Empire State Building` address, select `Empire State Building` in the `Search in Address` field.  
You should now see your `MyShop` organization, as this one is connected with the `Empire State Building` address.  
Furthermore, you can also see the persons that are connected to the 'Empire State Building' address.  
To see those results, we need to talk a bit more about the lower part of the screen in the next section.  

> [!TIP]
> The two buttons `Reload Results` and `Reset Search` at the bottom of the search parameters let you either reload the results according to your search parameters or reset all of the search parameters.  
> The reload button might help if you're missing a specific result in the list or a result wasn't updated correctly.  
> Please create an issue in this case, so the bug can be investigated.  

### Search Results
On the lower part of the screen are the search results.  
Without any search parameters, all of the entries will be shown.  
> [!NOTE]
> The results show all entries, even `Derivatives`.  
> This way, you can directly find and open a specific derivative without going through all the parents.

The `Organization`, `Person`, and `Address` buttons will let you switch between the different tables.  
> [!IMPORTANT]
> The results are not all shown in one table.  
> They're separated into the `Organization`, `Person`, and `Address` tables respectively.  

# Derivatives [Advanced]
At the bottom of every `Organization`, `Person`, and `Address` edit dialog is a `Derivatives` field.  
Here, you can create a new derivative of an already existing entry, by clicking on `Add`.  
This will open a new window with the exact same features as the original entry.  

> [!TIP]
> You can create as much derivatives of the same parent or in a chain as you want.  
> There is no limit.  

> [!IMPORTANT]
> Derivatives are **not** shown in the main window's tables.  
> You can only find them either in the settings or the derivatives field of the parent's entry.  

The feature helps you organize similar entries in an efficient way without entering redundant data.  
Additionally, changes in the parent automatically affect all derivatives.  
But the best way to learn the possibilities is by going through an example:  

Switch to the `Address` tab and open the `Empire State Building` entry.  
![Screenshot Address Edit Dialog_Derivatives](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/4f4f2574-757e-4f81-8b93-18a6bb5a551a)

Scroll to the bottom and take a look at the `Other` entry we did earlier: `Room: 8002`  
Imagine we now have two different rooms at the same address, that we want to connect with organizations and persons.  
One option would be to duplicate the existing entry and just modify the `Other` entry.  
But as we want to reduce redundant data, we're using derivatives instead.  

First, remove the `Other` entry with the room number from the current entry by disabling the switch.  
The `Other` list is empty now.  
After that, you save the entry and open it again.  

> [!IMPORTANT]
> Derivatives always use the last saved state of their parent as a base.  
> Therefore, changes that have not yet been saved will not be reflected in the derivatives window, before you save them!  

Now you click on `Add` in the `Derivatives` field.  
This opens a new `Address` window prefilled with the parent's values:  
![Screenshot Address Edit Dialog_DerivativesChild](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/4a4dbd2e-1d16-4956-9e46-edea6e5ecf14)

As always, you need to provide a name for the entry.  
We call it `Empire State Building` and write `Room 8002` into the `Notes` section to make it easier to differentiate and find in future selections.  
![Screenshot Address Edit Dialog_DerivativesChild_2](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/c0f124bc-3e49-4100-8416-5255cd9b3abe)

The switch next to each field now has an additional meaning.  
Disabling it will not delete the value, but derive it from the parent (and the parent's parent and so on, if that's the case).  
If the parent's value isn't set, the derivatives value will be empty as well.  
On the other hand, enabling the switch will allow you to overwrite the parent's value.  
It is prefilled with the derived value, but it can bet set to any value (including left empty).  

> [!NOTE]
> As long as the switch is disabled, the value will always be derived.   
> If the parent's value changes, the update is automatically reflected in every child.  

> [!TIP]
> Derivatives work in a tree structure.  
> The best way to use them is by refining your entries further with every step (e.g. by adding a room number in a derivative instead of removing one).  

To finish this derivative, we add the room number to the `Other` field:  
![Screenshot Address Edit Dialog_DerivativesChild_3](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/9acba961-6259-4af0-859c-334b1bf0b198)

Now click on `Save` to save the changes and close the window.  

> [!IMPORTANT]
> Every derivative is handled on it's own.  
> This means, that saving a derivative and clicking on `Abort` in the associated parent right after will still apply the derivative's changes!  
> *[Same applies to connections in the `Organization` dialog]*

You're now back in the parent entry.  
Now, we duplicate the derivative value, that we just created, by selecting it and clicking on `Duplicate`.  
Double click the copied entry (has a `- Copy` suffix) to open it.  
Change both the `Note` and `Other 1` field to `Room 8001`.  
Click on save to apply the changes.  

To sum it up, we created two new derivatives that derive from the `Empire State Building` entry.  
Each derivative reflects a different room number, so you can have multiple room numbers at the same address without inputting the same address over and over again.  
Additionally, changes in the parent are automatically reflected in the child entries (as long as they are not overwritten by the child).  
Of course, This feature enables many things, but don't overdo it.  

> [!NOTE]
> Derivatives can be used for connections just like normal entries.  

## Derivatives in Search
Derivatives show up in the search like normal entries.  
This way you, can get to your derivative faster without stepping through all the parents.  

> [!IMPORTANT]
> Derived fields are shown as `null` in the search results for derivatives.  
> This is to improve the performance when using a lot of entries.  
> Nevertheless, it has the benefit of only seeing the root of each value in your search.  
> For example, if you search for the postalcode `10001`, only the parent entry will appear, as this is the only entry where you can change the value if you want to, as the derivatives are updated automatically.  

# Keyboard Navigation [Advanced]
Most of the day to day activities can be controlled by only using the keyboard.  

## Supported Keys
The following keys can be used *(not a complete list of all actions)*:  
- `ESC` - close the current window (often needs to be pressed twice to confirm)  
- `RETURN` - presses the currently focused button; in case of a text field the `Save` button will be highlighted; opens a table entry  
- `TAB` or `RIGHT Arrow` - Move focus to the next element  
- `BACKTAB` (== `SHIFT` + `TAB`) or `LEFT Arrow` - Move focus to the element before  
- `UP Arrow` - Move focus to the element to the top  
- `DOWN Arrow` - Move focus to the element to the bottom  

> [!TIP]
> Additional global key combinations (platform dependent) can be found under `Help` -> `About` in the program's menu.  

> [!NOTE]
> When a disabled element is selected, it will automatically pass the focus on to the next element in the same direction.  

### Additional or overwritten keys for tables
- `CTRL` + `A` - Add new entry  
- `CTRL` + `D` - Duplicate selected entry  
- `BACKSPACE` - Delete selected entry  
- `HOME` - Go to the top  
- `END` - Go to the end  
- `ESC` - Move focus out of table  
- `LEFT Arrow` - move focus to the element on top of the table  
- `RIGHT Arrow` - move focus to the element underneath the table  

## Focus
Only the element that has the focus will accept the key events (apart from global key combinations, they will always work unless conflicting with local key combinations).  
By using the mouse and clicking on an element, it will get the focus automatically.  

> [!TIP]
> When the focus gets lost, just click on an element to manually set the focus to it.  

When an element has focus, it will have a special color fade to it at the upper and lower edge:  
![Button Focus](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/8bf478ef-3468-4d9a-a518-a84e9b784367)

The `Edit` button is focused in this example, while the `Duplicate` button is not.  

> [!NOTE]
> Only one element can have the focus at a time.  

> [!TIP]
> The windows already preselect the focus on the most likely option the user will do.  
> (e.g. focusing `Proceed` instead of `Abort` on an action)  

# Change Language  
Select `Settings` in the Menubar and click on `Change Language`.  
By default, the language will be set to your operating system's language (`Follow System`).  
If the system's language is not available for the program, the default `English Development (Fallback)` language is used.  
It is named that way, because especially the error messages are more technically detailed and therefore harder to read for a regular user.  
The menu let's you change the language to a specific, available language.  

![Screenshot Change Language Dialog](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/3389c593-63b1-4f21-a198-3abb82c30f7b)

> [!IMPORTANT]
> The program has to be manually restarted for any language change to take effect.  

# Uninstall Program  
To prepare the uninstall process of the program, select `Prepare Program Uninstall` from the Menubar.  
This will remove any changes made to the operating system, like the shortcut and registry entries in Windows.  
After executing the uninstall function, the program will close itself.  
You can now safely delete all the files related to the program.  

> [!TIP]
> If you want to revert the decision, just open the program again.  
> This will bring the modifications back, if not disabled by the user previously.  

# Report a Bug  
Use GitHub's `Issues` feature to create a bug report: [ODM::Issues](https://github.com/Philipp66904/OrganizationDataManagement/issues)  
Include as many details as you can, so that the problem can be reproduced.  

> [!IMPORTANT]
> Never share your personal details like the database used or screenshots of your data!  