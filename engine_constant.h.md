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
#### Public Functions
>**Public Function:** `static wchar_t* To_WChar(const char* p_msg)`\
**Public Function:** `static char* To_Char(const wchar_t* p_msg)`\
**Public Function:** `static wchar_t* Evaluate_TWCStr(std::any p_str)`\
**Public Function:** `static char* Evaluate_TCStr(std::any p_str)`\
**Public Function:** `static std::wstring To_WString(const char* p_msg)`\
**Public Function:** `static std::wstring To_WString(std::string p_msg)`\
**Public Function:** `static std::string To_String(const wchar_t* p_msg)`\
**Public Function:** `static std::string To_String(std::wstring p_msg)`\
**Public Function:** `static std::wstring Evaluate_TWStr(std::any p_str)`\
**Public Function:** `static std::string Evaluate_TStr(std::any p_str)`\
#### Protected Functions
>**Protected Function:** `static void Calc_Delta_Time()`\
**Protected Function:** `static void Calc_Elapsed_Time(GLFWwindow* p_main_window)`\
**Protected Function:** `static void Wait()`
##### static wchar_t* To_WChar(const char* p_msg)
>**Purpose:**\
**Parameters:** X\
**(1):**\
**Purpose:**
##### static char* To_Char(const wchar_t* p_msg)
##### static wchar_t* Evaluate_TWCStr(std::any p_str)
##### static char* Evaluate_TCStr(std::any p_str)
##### static std::wstring To_WString(const char* p_msg)
##### static std::wstring To_WString(std::string p_msg)
##### static std::string To_String(const wchar_t* p_msg)
##### static std::string To_String(std::wstring p_msg)
##### static std::wstring Evaluate_TWStr(std::any p_str)
##### static std::string Evaluate_TStr(std::any p_str)
### Mutators
>**Mutator:** `static void Set_Window_Width(const uint32_t&& p_window_width)`\
**Mutator:** `static void Set_Window_Height(const uint32_t&& p_window_height)`\
**Mutator:** `static void Set_Hafe_Window_Width(const uint32_t&& p_hafe_window_width)`\
**Mutator:** `static void Set_Hafe_Window_Height(const uint32_t&& p_hafe_window_height)` \
**Mutator:** `static void Set_Window_Name(const wchar_t* p_window_name)`\
**Mutator:** `static void Set_Window(GLFWwindow* p_window)`\
**Mutator:** `static void Set_Mouse_Coords(const int32_t&& p_x, const int32_t&& p_y)`\
**Mutator:** `static void Set_Debug_Function(const PW_FUNCTION&& p_new_function)`
### Accessors
>**Accessor:** `static const int32_t& Window_Width()`\
**Accessor:** `static const int32_t& Window_Height()`\
**Accessor:** `static const int32_t& Hafe_Window_Width()`\
**Accessor:** `static const int32_t& Hafe_Window_Height()`\
**Accessor:** `static const wchar_t*& Window_Name()`\
**Accessor:** `static const int32_t& Mouse_X_Coord()`\
**Accessor:** `static const int32_t& Mouse_Y_Coord()`\
**Accessor:** `static const float& Inverse_Z_Tan()`\
**Accessor:** `static const glm::vec2& Gravity()`\
**Accessor:** `static PW_DUNI_PTR(GLFWwindow, Destroy_GLFW)* Window()`\
**Accessor:** `static const float& Delta_Time()`\
**Accessor:** `static const std::clock_t& Current_Time()`\
**Accessor:** `static const int32_t& FPS_Max()`\
**Accessor:** `static const float& FPS_Average()`\
**Accessor:** `static const int32_t& FPS()`\
**Accessor:** `static const int32_t& Last_FPS()`
### Variables
#### Public Variables
>**Public Variable:** `static constexpr uint32_t PW_SCALE_FACTOR = 32`\
**Public Variable:** `static constexpr uint32_t PW_FONT_RESOLUTION = 48`\
**Public Variable:** `static constexpr uint32_t PW_SCROLL_WHEEL_FORWARD = 0xa1`\
**Public Variable:** `static constexpr uint32_t PW_SCROLL_WHEEL_BACKWARD = 0xa2`\
**Public Variable:** `static constexpr uint32_t PW_CONDIONAL_EVENT = 0xb1`\
**Public Variable:** `static constexpr uint32_t PW_ACONDIONAL_EVENT = 0xb2`\
**Public Variable:** `static constexpr uint32_t PW_COLLISION_EVENT = 0xb3`\
**Public Variable:** `static constexpr uint32_t PW_CLICK_EVENT = 0xb4`\
**Public Variable:** `static constexpr uint32_t PW_HOVER_EVENT = 0xb5`\
**Public Variable:** `static constexpr uint32_t PW_MOUSE_EVENT = 0xf0`\
**Public Variable:** `static constexpr uint32_t PW_KEYBOARD_EVENT = 0xf1`\
**Public Variable:** `static constexpr uint32_t PW_SCROLL_EVENT = 0xf2`\
#### Private Variables
>**Private Variable:** `static int32_t m_window_width`\
**Private Variable:** `static int32_t m_window_height`\
**Private Variable:** `static int32_t m_hafe_window_width`\
**Private Variable:** `static int32_t m_hafe_window_height`\
**Private Variable:** `static const wchar_t* m_window_name`\
**Private Variable:** `static PW_DUNI_PTR(GLFWwindow, Destroy_GLFW) m_current_window`\
**Private Variable:** `static int32_t m_frames`\
**Private Variable:** `static int32_t m_last_frames`\
**Private Variable:** `static bool m_engine_start`\
**Private Variable:** `static std::clock_t m_start_time`\
**Private Variable:** `static std::clock_t m_end_time`\
**Private Variable:** `static float m_delta_time`\
**Private Variable:** `static float m_elapsed_time`\
**Private Variable:** `static int32_t m_fps_max`\
**Private Variable:** `static std::vector<int16_t> m_fps_averager`\
**Private Variable:** `static float m_fps_average`\
**Private Variable:** `static int32_t m_mouse_x_position`\
**Private Variable:** `static int32_t m_mouse_y_position`\
**Private Variable:** `static const float m_inverse_z_tan`\
**Private Variable:** `static const glm::vec2 m_physics_gravity`\
**Private Variable:** `static PW_FUNCTION m_debug_info`