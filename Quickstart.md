> [!NOTE]
> The Quickstart is supposed to give you the basic knowledge to understand and use the core functions of the program.  
> It is meant to be read from top to bottom, as it may require things explained earlier.  
> If you want to, you can skip the `[Advanced]` topics as they are not required again later in the guide.  
> Nevertheless, you will learn the full functionality by using the program.  

# Starting the Application
Double click on `OrganizationDataMangement.exe` or execute `python main.py`, depending on your type of installation, to start the application the first time.  
It will automatically open a new file so you can hop right in.  
It should look something like this:  
<img src="https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/ae6dd927-e0a3-4206-a2e0-288fc8e67c85" width="201" height="316" />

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

## Adding a person
Switch to the **Person** tab and click on `Add` at the bottom.  
This will open a new window:  
![Screenshot Person Edit Dialog](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/48e21054-1e90-4b6f-adca-2579f23ed7a3)

> [!TIP]
> Scroll down to see all the fields.  

Here you can enter details for the person.  
The `Entry Name`, `Note`, and `Derivates` fields exist for the Person, Address, and Organization entries.  
You will recognize them later.  
Everything between the `Name` and `Note` field is specific to the Person.  

The only required input (same applies to Address and Organization) is the `Entry Name` (just called `Name` in Address and Organization).  
Multiple entries can have the same name, but this isn't recommended.  
If you really need to, you can add a Note to differentiate between the entries.  

The switch to the right of the fields allows you to enable or disable the specific field.
If it is enabled, you can add a text into the field.  
Clicking into a disabled field will automatically enable it.  
Disabling the switch will delete all the contents from the field.  
This switch is specifically interesting for the **Derivates** feature, explained later.

![Screenshot Person Edit Dialog_Demo Values](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/8efdb11f-2aaf-4ee0-81aa-b2f2c17f92ff)

After entering the information, you need to click on `Save` at the bottom, which will close the window.  
> [!CAUTION]
> If you click on `Abort` or close the window, your changes will be gone!  

You should now see your newly created person in the table:  
![Screenshot Person Tab_Demo Values](https://github.com/Philipp66904/OrganizationDataManagement/assets/62964107/151cc406-8347-43ef-a9b7-5a08f8386c7d)

The green, downward facing arrow next to `name` indicates that the table is sorted by name in alphabetical order.  
Clicking on `name` will reverse the order.  
Moreover, you can click on any other category to change the sorting.  

Clicking on an entry once will select the entry.  
Furthermore, only one entry can be selected at a time.  
While an entry is selected, the button `Edit`, `Duplicate`, and `Delete` buttons on the bottom will become active.  
Clicking on `Edit` will open the same window as before with the stored values.  
`Duplicate` and `Delete` should be pretty self-explanatory.  

Double clicking on an entry will open it like the `Edit` button does.  

## Adding an Address
*Work in progress...*

## Saving the file

# Derivates [Advanced]

# Keyboard Navigation [Advanced]

# Change Language