# label API

label is a widget that displays non-editable text that can be formatted and positioned within a frame. Note that label is derived from the **widget** base class so that the widget's public member functions also apply to label. Public member functions of the **label** class include:

```
label(frame* parent, const std::string& special_operation = "none", bool start_logging=false, const std::string& logging_file_path="label.log")
void set_output(const std::string& output)
void set_colors(std::vector<format_tools::index_format> colors)
std::vector<format_tools::index_format> get_colors()
```

---
# Function Descriptions
---
## label
**label(frame\* parent, const std::string& special_operation = "none", bool start_logging=false, const std::string& logging_file_path="label.log")**
```
Description:
the constructor of the class responsible for adding the widget to a parent frame and initializing logging

Parameters:
frame* parent - the frame that the label should be placed in
std::string special_operation - optional parameter used to define how the label widget should be placed in the frame (leaving blank will result in the widget being placed to the right of the last widget, "new line" will result in the widget being placed below on a new line, and "merge" will result in the widget being placed below the last widget but still in the same row)
bool start_logging - if set to true, a log file will be created where logs from label member functions will be listed
std::string logging_file_path - set the absolute or relative path to the logging file (if not specified, the log file will be created as label.log)
```

---
## set_output
**void set_output(const std::string& output)**
```
Description:
sets the text inside the label

Parameters:
const std::string& output - text that should be displayed in the label
```

---
## set_colors
**void set_colors(std::vector<format_tools::index_format> colors)**
```
Description:
sets colors of text in the label (color specified at index will continue until another color is specified and colors will not be set if index in color is less than zero or longer than the length of the text in the label)

Parameters:
const std::vector<format_tools::index_format>& colors - vector of colors to apply to text in the label (look at format_tools for reference to index_format structure)
```

---
## get_colors
**std::vector<format_tools::index_format> get_colors()**
```
Description:
get colors currently being applied to text in label

Return value:
std::vector<format_tools::index_format> - colors currently being applied to text in label
```