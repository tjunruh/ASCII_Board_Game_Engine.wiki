# frame API

frame is responsible for spacing widgets on the terminal and managing the data of all widgets. All widgets must have a parent frame. Public member functions of the frame class include:
```
frame(bool start_logger=false, const std::string& logging_file_path="frame.log")
void display()
bool stale()
void set_controls(int select, int quit, int up, int down, int left, int right)
void get_controls(int& select, int& quit, int& up, int& down, int& left, int& right)
int get_selection()
void set_coordinate_width_multiplier(float multiplier, int row, int column)
float get_coordinate_width_multiplier(int row, int column)
void set_spacer_character(char character)
char get_spacer_character()
void enable_dec(bool enable)
bool dec_enabled()
void enable_color(bool enable)
bool color_enabled()
void set_dec_format_characters(char horizontal_char, char vertical_char, char intersection_char, char endpoint_char)
void get_dec_format_characters(char& horizontal_char, char& vertical_char, char& intersection_char, char& endpoint_char)
void set_default_background_color(int color)
void set_default_foreground_color(int color)
int get_default_background_color()
int get_default_foreground_color()
void use_fake_console_dimensions()
void use_true_console_dimensions()
void set_fake_console_width(int width)
void set_fake_console_height(int height)
std::string get_frame_output()
int start_logging(const std::string& file_path)
void stop_logging()
int reset_logging(const std::string& file_path)
```

---
# Function Descriptions
---
## frame
**frame(bool start_logger=false, const std::string& logging_file_path="frame.log")**
```
Description:
the constructor of the class where debug logging can be started if desired

Parameters:
bool start_logger - starts debug logging if set to true
const std::string& logging_file_path - absolute or relative path to file that should hold logging content
```

---
## display
**void display()**
```
Description:
displays the entire frame which includes all widgets that have the frame as their parent
```

---
## stale
**bool stale()**
```
Description:
returns true if the terminal size has changed and the frame has not been regenerated

Return value:
bool - true if the terminal size has changed and the frame has not been regenerated, false otherwise
```

---
## set_controls
**void set_controls(int select, int quit, int up, int down, int left, int right)**
```
Description:
defines buttons used to move up, down, left, right, select a widget, or exit in the get_selection function

Parameters:
int select - ascii code defining keystroke to select a widget
int quit - ascii code defining keystroke to exit selection
int up - ascii code defining keystroke to highlight widget one row up
int down - ascii code defining keystroke to highlight widget one row down
int left - ascii code defining keystroke to highlight widget one column left
int right - ascii code defining keystroke to highlight widget one column right
```

---
## get_controls
**void get_controls(int& select, int& quit, int& up, int& down, int& left, int& right)**
```
Description:
retrieves the buttons used to move up, down, left, right, select a widget, or exit in the get_selection function

Parameters:
int& select - ascii code defining keystroke to select a widget
int& quit - ascii code defining keystroke to exit selection
int& up - ascii code defining keystroke to highlight widget one row up
int& down - ascii code defining keystroke to highlight widget one row down
int& left - ascii code defining keystroke to highlight widget one column left
int& right - ascii code defining keystroke to highlight widget one column right
```

---
## get_selection
**int get_selection()**
```
Description:
blocking function that allows the user to select a widget and then returns the ID of the widget selected

Return value:
int - ID of selected widget (-1 if none are selected)
```

---
## set_coordinate_width_multiplier
**void set_coordinate_width_multiplier(float multiplier, int row, int column)**
```
Description:
sets the width multiplier of widget located at specified row and column (widget must exist at coordinate, otherwise, the multiplier is discarded) 

Parameters:
float multiplier - used to determine the width of the widget as a percentage of the total terminal width (if there are three widgets in a row with multipliers of 1.0, 3.0, and 2.0, there widths would be 1/6, 3/6, and 2/6 of the total terminal width respectively)
int row - row coordinate of widget in frame that should have its width multiplier set
int column - column coordinate of widget in frame that should have its width multiplier set
```

---
## get_coordinate_width_multiplier
**float get_coordinate_width_multiplier(int row, int column)**
```
Description:
get the width multiplier of widget located at specified row and column

Parameters:
int row - row coordinate of widget in frame to retrieve width multiplier from
int column - column coordinate of widget in frame to retrieve width multiplier from

Return value:
float - retrieved width multiplier (0.0 if widget is not found)
```

---
## set_spacer_character
**void set_spacer_character(char character)**
```
Description:
sets the spacer character used to draw horizontal lines when a spacer is in a row by its self

Parameters:
char character - character used to draw vertical lines
```

---
## get_spacer_character
**char get_spacer_character()**
```
Description:
gets the spacer character used to draw horizontal lines when a spacer is in a row by its self

Return value:
char - character used to draw vertical lines
```

---
## enable_dec
**void enable_dec(bool enable)**
```
Description:
enables or disables dec line drawing characters to be interpreted on the terminal when frame or child widgets display

Parameters:
bool enable - enables dec if true and disables dec if false
```

---
## dec_enabled
**bool dec_enabled()**
```
Description:
indicates if dec line drawing is enabled or disabled for frame and child widgets

Return value:
bool - true if dec is enabled and false if dec is disabled
```

---
## enable_color
**void enable_color(bool enable)**
```
Description:
enables or disables color to be rendered when frame or child widgets display (only ascii_board uses color)

Parameters:
bool enable - enables color if true and disables color if false
```

---
## disable_color
**void disable_color()**
```
Description:
disables color from being rendered when frame or child widgets display (only ascii_board uses color)
```

---
## color_enabled
**bool color_enabled()**
```
Description:
indicates if color is enabled or disabled for frame and child widgets

Return value:
bool - true if color is enabled and false if color is disabled
```

---
## set_dec_format_characters
**void set_dec_format_characters(char horizontal_char, char vertical_char, char intersection_char, char endpoint_char)**
```
Description:
sets characters to be searched for when dec is enabled to draw lines in place of connected dec format characters

Parameters:
char horizontal_char - character where a horizontal line should be rendered
char vertical_char - character where a vertical line should be rendered
char intersection_char - character where a + intersection of four points should be rendered
char endpoint_char - character where either two point or three point intersections should be rendered
```

---
## get_dec_format_characters
**void get_dec_format_characters(char& horizontal_char, char& vertical_char, char& intersection_char, char& endpoint_char)**
```
Description:
gets characters to be searched for when dec is enabled to draw lines in place of connected dec format characters

Parameters:
char& horizontal_char - character where a horizontal line should be rendered
char& vertical_char - character where a vertical line should be rendered
char& intersection_char - character where a + intersection of four points should be rendered
char& endpoint_char - character where either two point or three point intersections should be rendered
```

---
## set_default_background_color
**void set_default_background_color(int color)**
```
Description:
when color is enabled, the default background color should be used whenever no other color is specified

Parameters:
int color - color code defining the color (color codes are provided in format_tools)
```

---
## set_default_foreground_color
**void set_default_foreground_color(int color)**
```
Description:
when color is enabled, the default foreground color (text) should be used whenever no other color is specified

Parameters:
int color - color code defining the color (color codes are provided in format_tools)
```

---
## get_default_background_color
**int get_default_background_color()**
```
Description:
returns the color code defining the default background color (color codes are provided in format_tools)

Return value:
int - color code defining the default background color
```

---
## get_default_foreground_color
**int get_default_foreground_color()**
```
Description:
returns the color code defining the default foreground color (text) (color codes are provided in format_tools)

Return value:
int - color code defining the default background color
```

---
## use_fake_console_dimensions
**void use_fake_console_dimensions()**
```
Description:
used for testing purposes to use fake console dimensions when no console exists
```

---
## use_true_console_dimensions
**void use_true_console_dimensions()**
```
Description:
used to exit testing mode using fake console dimensions to instead use the dimensions of the actual console
```

---
## set_fake_console_width
**void set_fake_console_width(int width)**
```
Description:
used for testing purposes to artificially set the consol's width when there is no console in use
```

---
## set_fake_console_height
**void set_fake_console_height(int height)**
```
Description:
used for testing purposes to artificially set the consol's height when there is no console in use
```

---
## get_frame_output
**std::string get_frame_output()**
```
Description:
generates and then returns the frame output that would be printed to the terminal

Return value:
std::string - frame output that would be printed to the terminal
```

---
## start_logging
**int start_logging(const std::string& file_path)**
```
Description:
starts logging debug logs from frame to a file

Parameters:
const std::string& file_path - absolute or relative path to file that should have frame debug logs written to

Return value:
int - status code that is either INVALID_PATH or SUCCESS
```

---
## stop_logging
**void stop_logging()**
```
Description:
stops logging debug logs from frame to a file
```

---
## reset_logging
**int reset_logging(const std::string& file_path)**
```
Description:
erases file at specified path and then continues to log debug information to file

Parameters:
const std::string& file_path - absolute or relative path to file that should be erased and then continue to have log messages written to

Return value:
int - status code that is either INVALID_PATH or SUCCESS
```