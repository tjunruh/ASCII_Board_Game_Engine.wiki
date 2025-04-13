# spacer API

spacer is similar to a widget but is not derived from the widget object. It is added to a frame for formatting reasons to either place whitespace in a row or to create a horizontal line between rows (horizontal line is created if the spacer is the only object in the row). The spacer object only consists of a constructor and no member functions:

```
spacer(frame* parent, float multiplier, const std::string& special_operation = "none", bool start_logging = false, const std::string& logging_file_path = "spacer.log")
```

---
# Function Descriptions:
---
## spacer
**spacer(frame\* parent, float multiplier, const std::string& special_operation = "none", bool start_logging = false, const std::string& logging_file_path = "spacer.log")**
```
Description:
the constructor of the class responsible for adding the object to a parent frame, defining the multiplier, and initializing logging

Parameters:
frame* parent - the frame that the spacer should be placed in
float multiplier - used to determine the width of the object as a percentage of the total terminal width (if there are three widgets/objects in a row with multipliers of 1.0, 3.0, and 2.0, their widths would be 1/6, 3/6, and 2/6 of the total terminal width respectively)
const std::string& special_operation - optional parameter used to define how the spacer should be placed in the frame (leaving blank will result in the object being placed to the right of the last object, "new line" will result in the object being placed below on a new line, and "merge" will result in the object being placed below the last object but still in the same row)
bool start_logging - if set to true, a log file will be created where logs from the spacer will be listed
const std::string& logging_file_path - set the absolute or relative path to the logging file (if not specified, the log file will be created as spacer.log)
```