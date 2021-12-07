# File Information
>**File Type:** Header Only\
**Disabled Warnings:** True
### Disabled Warnings
>**Warning:** 4003\
**Warning:** 4005\
**Warning:** 4267\
**Warning:** 6385\
**Warning:** 6386\
**Warning:** 26451\
**Warning:** 26812
# Special Definitions
## Type Definitions
>**uint64_t** PW_ID\
**int32_t** PW_INPUT_TYPE\
**int32_t** PW_KEY_CODE\
**int32_t** PW_BUTTON_CODE\
**int32_t** PW_SCROLL_ACTION\
**int32_t** PW_COMPLEX_EVENT\
**int32_t** PW_EVENT_ID\
**int32_t** PW_FONT_ID\
**int32_t** PW_TRIGGER\
**int32_t** PW_STATE\
**const wchar_t*** PW_NAME_ID\
**std::tuple<bool, std::wstring, std::vector<std::tuple<std::wstring, bool>>>** PW_PROJECT_FILE\
**std::function<void()>** PW_FUNCTION
# Classes
>**Class:** pw::cm::Engine_Constant
## Class Engine_Constant
>**Description:** Engine_Constant holds engine wide information for many other classes to use. This is non-specific engine information that usually is updated every frame with a few exceptions. Information within the class is hidden though accessor functions.
### Structures
>**Structure:** Destroy_GLFW
### Macros
>**Macro:** `TO_WCHAR(c_str)`\
**Macro:** `TO_CHAR(w_str)`\
**Macro:** `TO_WSTRING(c_str)`\
**Macro:** `TO_STRING(w_str)`
#### TO_WCHAR
>**Purpose:** Converts char string to wchar_t string. Heap allocated.\
**Parameters:** 1\
**(1):** ANY_STRING_TYPE c_str\
**Purpose:** A character string for conversion.
#### TO_CHAR
>**Purpose:** Converts wchar_t string to char string. Heap allocated.\
**Parameters:** 1\
**(1):** ANY_STRING_TYPE w_str\
**Purpose:** A character string for conversion.
#### TO_WSTRING
>**Purpose:** Converts char string to wchar_t string. Returns std::wstring. \
**Parameters:** 1\
**(1):** ANY_STRING_TYPE c_str\
**Purpose:** A character string for conversion.
#### TO_STRING
>**Purpose:** Converts wchar_t string to char string. Returns std::string. \
**Parameters:** 1\
**(1):** ANY_STRING_TYPE w_str\
**Purpose:** A character string for conversion.
### Constructors
#### No Constructor
### Functions
>**Function:** `static wchar_t* To_WChar(const char* p_msg)`\
**Function:** `static char* To_Char(const wchar_t* p_msg)`\
**Function:** `static wchar_t* Evaluate_TWCStr(std::any p_str)`\
**Function:** `static char* Evaluate_TCStr(std::any p_str)`\
**Function:** `static std::wstring To_WString(const char* p_msg)`\
**Function:** `static std::wstring To_WString(std::string p_msg)`\
**Function:** `static std::string To_String(const wchar_t* p_msg)`\
**Function:** `static std::string To_String(std::wstring p_msg)`\
**Function:** `static std::wstring Evaluate_TWStr(std::any p_str)`\
**Function:** `static std::string Evaluate_TStr(std::any p_str)`
#### static wchar_t* To_WChar(const char* p_msg)
>**Purpose:**\
**Parameters:** X\
**(1):**\
**Purpose:**
#### static char* To_Char(const wchar_t* p_msg)
>**Purpose:**\
**Parameters:** X\
**(1):**\
**Purpose:**
#### static wchar_t* Evaluate_TWCStr(std::any p_str)
>**Purpose:**\
**Parameters:** X\
**(1):**\
**Purpose:**
#### static char* Evaluate_TCStr(std::any p_str)
>**Purpose:**\
**Parameters:** X\
**(1):**\
**Purpose:**
#### static std::wstring To_WString(const char* p_msg)
>**Purpose:**\
**Parameters:** X\
**(1):**\
**Purpose:**
#### static std::wstring To_WString(std::string p_msg)
>**Purpose:**\
**Parameters:** X\
**(1):**\
**Purpose:**
#### static std::string To_String(const wchar_t* p_msg)
>**Purpose:**\
**Parameters:** X\
**(1):**\
**Purpose:**
#### static std::string To_String(std::wstring p_msg)
>**Purpose:**\
**Parameters:** X\
**(1):**\
**Purpose:**

### Mutators
### Accessors
### Variables
