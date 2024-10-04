# menu API

menu is a widget that displays options/items that can be selected by the user. Note that menu is derived from the **widget** base class so that the widget's public member functions also apply to label. Public member functions of the **menu** class include:

```
menu(frame* parent, std::string special_operation="none", bool start_logging=false, std::string logging_file_path="menu.log")
int append_item(std::string item)
void set_cursor(char cursor)
void set_controls(int select, int up, int down, int quit)
void get_controls(int& select, int& up, int& down, int& quit)
std::string get_selection()
void enable_quit()
void disable_quit()
void display()
void sync()
```

---
# Function Descriptions
---
## menu
**menu(frame\* parent, std::string special_operation="none", bool start_logging=false, std::string logging_file_path="menu.log")**
```
Description:
the constructor of the class responsible for adding the widget to a parent frame and initializing logging

Parameters:
frame* parent - the frame that the menu should be placed in
std::string special_operation - optional parameter used to define how the menu widget should be placed in the frame (leaving blank will result in the widget being placed to the right of the last widget, "new line" will result in the widget being placed below on a new line, and "merge" will result in the widget being placed below the last widget but still in the same row)
bool start_logging - if set to true, a log file will be created where logs from menu member functions will be listed
std::string logging_file_path - set the absolute or relative path to the logging file (if not specified, the log file will be created as menu.log)
```

---
## append_item
**int append_item(std::string item)**
```
Description:
append item to the bottom of the menu

Parameters:
std::string item - title of the item to be appended to the bottom of the menu

Return value:
int - status code that is either DUPLICATE_ELEMENT or SUCCESS
```

---
## set_curser
**void set_cursor(char cursor)**
```
Description:
set the character used to designate which menu item is highlighted

Parameters:
char curser - character that should be used to highlight elements in menu
```

---
## set_controls
**void set_controls(int select, int up, int down, int quit)**
```
Description:
defines the buttons used to select menu items, move the highlight character up and down, and quit the menu without selecting an item

Parameters:
int select - ascii code defining keystroke to select an item
int quit - ascii code defining keystroke to exit selection
int up - ascii code defining keystroke to highlight item one row up
int down - ascii code defining keystroke to highlight item one row down
```

---
## get_controls
**void get_controls(int& select, int& up, int& down, int& quit)**
```
Description:
get the buttons used to select menu items, move the highlight character up and down, and quit the menu without selecting an item

Parameters:
int& select - ascii code defining keystroke to select an item
int& quit - ascii code defining keystroke to exit selection
int& up - ascii code defining keystroke to highlight item one row up
int& down - ascii code defining keystroke to highlight item one row down
```

---
## get_selection
**std::string get_selection()**
```
Description:
blocking function that allows the user to select a menu item and then returns the name of the item selected

Return value:
name of item selected (empty string returned if no item selected)
```

---
## enable_quit
**void enable_quit()**
```
Description:
enables user to exit menu without selecting anything
```

---
## disable_quit
**void disable_quit()**
```
Description:
disables user to exit menu without selecting anything
```

---
## display
**void display()**
```
Description:
displays the latest state of the menu on the frame by only updating the menu and not the entire frame
```

---
## sync
**void sync()**
```
Description:
updates the latest state of the menu to the frame
```