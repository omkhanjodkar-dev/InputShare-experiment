# InputShare Project Analysis

## Overview
**InputShare** is a Python-based application that enables sharing keyboard and mouse control from a Windows computer to an Android device via ADB (Android Debug Bridge). It supports both wired (USB) and wireless connections.

## Core Technologies
- **Python** with GUI framework (`customtkinter`)
- **scrcpy** server for Android screen control
- **ADB (Android Debug Bridge)** for device communication
- **pynput** for capturing mouse and keyboard input on Windows
- Socket programming for client-server communication

---

## Project Structure

### 📁 Root Files

#### `main.py` - Application Entry Point
**Purpose**: Main orchestrator that initializes and coordinates all components.

**Key Functions**:
- `close_notification_resolver(errno)`: Handles error notifications when the app terminates
- Main execution flow:
  1. Starts ADB server
  2. Opens connection window (wired/wireless selection)
  3. Deploys scrcpy server to Android device
  4. Optionally deploys reporter server (for edge toggling feature)
  5. Starts system tray icon
  6. Launches main input control loop
  7. Handles cleanup on exit

**When to Edit**: 
- Modify application startup sequence
- Add/remove initialization steps
- Change error handling at app level

---

#### `requirements.txt`
**Purpose**: Lists all Python dependencies needed to run the application.

**Dependencies**:
- `adbutils`: ADB communication library
- `customtkinter`: Modern GUI framework
- `pynput`: Keyboard and mouse input capture
- `notify_py`: System notifications
- `pyperclip`: Clipboard operations
- `pystray`: System tray icon
- `screeninfo`: Get screen information

---

#### `setup.iss`
**Purpose**: Inno Setup script for creating Windows installer.

**When to Edit**:
- Change installer configuration
- Modify installation paths
- Update version information

---

### 📁 `input/` - Input Handling Module

#### `controller.py` - Main Input Control Loop
**Purpose**: Core controller that manages keyboard/mouse event routing and input redirection toggling.

**Key Components**:
- `schedule_toggle(force)`: Switches input between PC and Android
- `schedule_exit(errno)`: Handles application exit
- `main_loop()`: Main event loop that:
  - Listens for keyboard/mouse events
  - Manages input redirection state
  - Handles clipboard sync when toggling
  - Shows/hides fullscreen mask
  - Manages edge portal (edge detection)

**Global State**:
- `is_redirecting`: Boolean indicating if input is being sent to Android
- `SWITCH_KEY_COMBINATION`: Hotkey to toggle (Ctrl+Alt by default)
- `EXIT_KEY_COMBINATION`: Hotkey to exit

**When to Edit**:
- Change hotkey combinations
- Modify toggle behavior
- Adjust debouncing duration (currently 0.25s)

---

#### `callbacks.py` - Event Callbacks
**Purpose**: Implements the actual logic for handling keyboard/mouse events and converting them to Android commands.

**Key Functions**:
- `callback_context_wrapper(client_socket)`: Factory that creates all callback functions
  - `keyboard_press_callback()`: Handles key press events
  - `keyboard_release_callback()`: Handles key release events
  - `mouse_move_callback()`: Handles mouse movement
  - `mouse_click_callback()`: Handles mouse clicks
  - `mouse_scroll_callback()`: Handles scroll wheel
  - `send_data()`: Sends events synchronously to Android
  - `send_data_async()`: Sends events asynchronously (for clipboard)

**When to Edit**:
- Modify key/mouse mapping behavior
- Add custom shortcuts
- Change how events are translated to Android

---

#### `edge_portal.py` - Edge Detection
**Purpose**: Implements edge toggling - automatically switches input when mouse reaches screen edge.

**Key Features**:
- `create_edge_portal()`: Main loop that detects when cursor hits screen edges
- Supports four positions: TOP, RIGHT, BOTTOM, LEFT
- `trigger_margin`: Configurable margin for triggering
- Automatically returns cursor to position before toggling

**When to Edit**:
- Adjust edge detection sensitivity
- Change which screen edges trigger toggling
- Modify cursor repositioning logic

---

### 📁 `ui/` - User Interface Components

#### `connecting_window.py` - Connection Setup Window
**Purpose**: GUI for pairing and connecting to Android devices.

**Features**:
- **Pairing Tab**: For first-time wireless connection setup
  - Input: IP address, port, pairing code
  - Function: `mount_pairing_view()`
- **Connecting Tab**: For establishing connection
  - Input: IP address and port
  - Function: `mount_connecting_view()`
  - Auto-scans port if only IP provided

**When to Edit**:
- Modify connection UI layout
- Change connection validation logic
- Add new connection methods

---

#### `settings.py` - Settings Window
**Purpose**: Configuration interface for application settings.

**Settings Include**:
- Clipboard sync toggle
- Keyboard-only sharing mode
- Edge toggling configuration
- Device position selection
- Trigger margin adjustment
- Language selection

**When to Edit**:
- Add new configuration options
- Modify settings UI

---

#### `tray.py` - System Tray Icon
**Purpose**: Creates system tray icon with menu for quick access.

**Menu Options**:
- Toggle input redirection
- Open settings
- Exit application

**When to Edit**:
- Add menu items
- Change tray icon behavior

---

#### `fullscreen_mask.py` - Visual Indicator
**Purpose**: Shows a subtle border overlay when input is redirected to Android.

**When to Edit**:
- Change mask appearance
- Modify visual feedback

---

### 📁 `server/` - Android Server Management

#### `__init__.py` - Server Deployment
**Purpose**: Orchestrates deployment of server components to Android device.

**Key Functions**:
- `deploy_scrcpy_server()`: 
  1. Pushes scrcpy-server to device
  2. Sets up port forwarding (default: 1234)
  3. Starts server process
  4. Connects client socket
- `deploy_reporter_server()`:
  1. Checks if reporter.apk is installed/updated
  2. Installs or updates APK if needed
  3. Starts reporter service

**When to Edit**:
- Change server deployment logic
- Modify port configurations

---

#### `scrcpy_receiver.py` - Scrcpy Server Handler
**Purpose**: Manages communication with the scrcpy server running on Android.

**Key Components**:
- `push_server()`: Copies scrcpy-server JAR to device
- `server_process_factory()`: Starts scrcpy server with specific flags
- `try_connect_server()`: Establishes socket connection and validates dummy byte
- `server_receiver_factory()`: Thread that receives clipboard data from Android
- `ReceivedClipboardText`: Shared state for clipboard sync

**Server Flags**:
- `tunnel_forward=true`: Use port forwarding
- `video=false`: Disable video streaming (we only need control)
- `audio=false`: Disable audio
- `control=true`: Enable input control
- `send_dummy_byte=true`: Connection validation

**When to Edit**:
- Change scrcpy server parameters
- Modify clipboard sync behavior

---

#### `reporter_receiver.py` - Reporter APK Handler
**Purpose**: Manages the reporter.apk that sends device position information for edge toggling.

**Key Components**:
- `install_server()`: Installs reporter.apk to device
- `start_server()`: Starts reporter service with broadcast intent
- `server_receiver_factory()`: Receives position data via socket

**When to Edit**:
- Update reporter APK version
- Modify position detection logic

---

#### `scrcpy-server` (Binary)
**Purpose**: Pre-compiled scrcpy server JAR that runs on Android device.

**Do Not Edit**: This is a binary file from the scrcpy project.

---

#### `reporter.apk` (Binary)
**Purpose**: Android app that detects and reports cursor position for edge toggling.

**Do Not Edit**: This is a compiled APK.

---

### 📁 `scrcpy_client/` - Android Protocol Implementation

#### `__init__.py` - Key Mapping
**Purpose**: Maps PC keyboard keys to Android scancodes/keycodes.

**Contains**:
- `ControlMsgType`: Enum of all control message types
- `key_scancode_map`: Dictionary mapping pynput keys to:
  - `SDL_Scancode` (for regular keys)
  - `HIDKeymod` (for modifier keys)
  - `AKeyCode` (for Android-specific keys like Home, Back)

**When to Edit**:
- Add custom key mappings
- Remap function keys to Android functions

---

#### `android_def.py` - Android Key Codes
**Purpose**: Defines Android `AKeyCode` constants.

**When to Edit**: Rarely - these are Android system constants.

---

#### `sdl_def.py` - SDL Scan Codes
**Purpose**: Defines SDL keyboard scancodes.

**When to Edit**: Rarely - these are SDL standard constants.

---

#### `hid_def.py` - HID Keymods
**Purpose**: Defines HID keyboard modifiers (Ctrl, Alt, Shift, etc.).

**When to Edit**: Rarely - these are HID standard constants.

---

#### `inject_event.py` - Keyboard Event Injection
**Purpose**: Creates binary messages to inject keyboard events to Android.

**Classes**:
- `KeyEvent`: Serializes key press/release events
- `KeyEmptyEvent`: Sends "all keys released" signal

**When to Edit**:
- Modify keyboard event serialization format

---

#### `hid_event.py` - HID Event Injection
**Purpose**: Creates binary messages for HID (mouse) events.

**Classes**:
- `HIDKeyboardEvent`: Creates keyboard HID reports
- `HIDMouseEvent`: Creates mouse HID reports

**When to Edit**:
- Modify mouse event serialization

---

#### `clipboard_event.py` - Clipboard Events
**Purpose**: Handles clipboard synchronization between PC and Android.

**Classes**:
- `GetClipboardEvent`: Request clipboard content from Android
- `SetClipboardEvent`: Send clipboard content to Android
- `GetClipboardEventResponse`: Parse clipboard content from Android

**When to Edit**:
- Modify clipboard sync behavior
- Change text encoding

---

### 📁 `utils/` - Utility Modules

#### `adb_controller.py` - ADB Management
**Purpose**: Wrapper for ADB operations.

**Key Functions**:
- `start_adb_server()`: Launches ADB server on non-default port (5038)
- `get_adb_client()`: Singleton ADB client instance
- `get_adb_device()`: Returns connected device
- `try_pairing()`: Pairs with device wirelessly
- `try_connect_device()`: Connects to device by IP:port
- `get_display_size()`: Gets Android device screen resolution

**Uses custom port (5038)** to avoid conflicts with Android Studio.

**When to Edit**:
- Change ADB server port
- Modify device selection logic

---

#### `config_manager.py` - Configuration Storage
**Purpose**: Manages user settings persistence.

**Configuration Options**:
- `sync_clipboard`: Enable clipboard sync
- `share_keyboard_only`: Disable mouse sharing
- `edge_toggling`: Enable edge detection
- `device_position`: Edge position (TOP/RIGHT/BOTTOM/LEFT)
- `trigger_margin`: Edge detection margin in pixels
- `language`: UI language (en/zh)

**Storage**: JSON file in user config directory

**When to Edit**:
- Add new configuration options
- Change default values

---

#### `clipboard.py` - Clipboard Operations
**Purpose**: Cross-platform clipboard handling with error handling.

**Functions**:
- `safe_copy()`: Copy text to clipboard with error handling
- `safe_paste()`: Paste text from clipboard with error handling

**When to Edit**:
- Add clipboard format support (images, files)

---

#### `logger.py` - Logging System
**Purpose**: Application logging to file.

**Log Types**: Info, Error, Server, Adb

**When to Edit**:
- Change log format
- Add log levels
- Modify log file location

---

#### `i18n.py` - Internationalization
**Purpose**: Multi-language support (English and Chinese).

**When to Edit**:
- Add new languages
- Add new translatable strings

---

#### `notification.py` - System Notifications
**Purpose**: Shows system notifications for errors and events.

**When to Edit**:
- Customize notification format

---

#### `__init__.py` - Utility Functions
**Purpose**: Common utility functions.

**Functions**:
- `script_abs_path()`: Get absolute path of script
- `screen_size()`: Get PC screen dimensions

---

#### `network/` - Network Utilities

##### `ip_check.py`
**Purpose**: Validates IP address format.

##### `port_check.py`
**Purpose**: Validates port numbers and IP:port strings.

##### `port_scan.py`
**Purpose**: Scans for open ADB port on device.

##### `port_finder_adb.py`
**Purpose**: Finds available port for ADB forwarding.

##### `port_manager.py`
**Purpose**: Manages port allocation for scrcpy and reporter servers.

**When to Edit**:
- Change default ports
- Modify port scanning logic

---

### 📁 `adb-bin/` - ADB Binaries

Contains Windows ADB executables:
- `adb.exe`: ADB command-line tool
- `AdbWinApi.dll`: Windows API library
- `AdbWinUsbApi.dll`: USB driver library

**Do Not Edit**: These are pre-compiled binaries.

---

### 📁 `docs/` - Documentation

Contains user documentation:
- `shortcuts_en.md` / `shortcuts_zh.md`: Keyboard shortcuts
- `faqs_en.md` / `faqs_zh.md`: Frequently asked questions
- `limitations_en.md` / `limitations_zh.md`: Known limitations
- `development_en.md` / `development_zh.md`: Development guide

---

### 📁 `screenshots/` - UI Screenshots

Contains screenshots for README documentation.

---

### 📁 `.github/` - GitHub Configuration

GitHub-specific files (workflows, issue templates, etc.).

---

## How It Works - Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│ 1. USER STARTS APPLICATION (main.py)                        │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. START ADB SERVER (utils/adb_controller.py)              │
│    - Launches ADB on port 5038                              │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. SHOW CONNECTION WINDOW (ui/connecting_window.py)         │
│    - User chooses: Wired or Wireless                        │
│    - For wireless: pair and connect                         │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. DEPLOY SCRCPY SERVER (server/__init__.py)               │
│    - Push scrcpy-server to Android                         │
│    - Start server process                                   │
│    - Connect via socket (port 1234)                         │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 5. DEPLOY REPORTER (if edge toggling enabled)              │
│    - Install/update reporter.apk                            │
│    - Start reporter service                                 │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 6. START SYSTEM TRAY ICON (ui/tray.py)                     │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 7. START INPUT CONTROL LOOP (input/controller.py)          │
│    - Listen for keyboard/mouse events                       │
│    - is_redirecting = False (input goes to PC)             │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 8a. USER PRESSES HOTKEY (Ctrl+Alt)                         │
│     → Toggle is_redirecting to True                        │
│     → Show fullscreen mask                                  │
│     → Start edge portal                                     │
│     → Events now sent to Android via callbacks             │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 8b. WHILE is_redirecting = True                            │
│     - Keyboard events → inject_event.py → scrcpy socket    │
│     - Mouse events → hid_event.py → scrcpy socket          │
│     - Clipboard sync active                                 │
│     - Edge detection active                                 │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 9. USER PRESSES HOTKEY AGAIN or CURSOR HITS EDGE           │
│    → Toggle is_redirecting to False                        │
│    → Hide fullscreen mask                                   │
│    → Pause edge portal                                      │
│    → Events now go to PC again                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Key Customization Points

### 1. Change Hotkeys
**File**: `input/__init__.py`
```python
SWITCH_KEY_COMBINATION = "<ctrl>+<alt>"  # Change this
EXIT_KEY_COMBINATION = "<ctrl>+<alt>+q"  # Change this
```

### 2. Modify Key Mappings
**File**: `scrcpy_client/__init__.py`

Add or modify entries in `key_scancode_map` dictionary.

### 3. Adjust Edge Detection
**File**: `input/edge_portal.py`
- `EDGE_PORTAL_LOOP_INTERVAL_SEC`: Polling interval
- Edge trigger logic in `create_edge_portal()`

### 4. Change Default Ports
**File**: `utils/network/port_manager.py`
- `scrcpy_port`: Default 1234
- `reporter_port`: Default 5005

### 5. Modify Settings Options
**File**: `utils/config_manager.py`

Add new configuration fields to `Config` dataclass.

### 6. Add Custom Shortcuts
**File**: `input/callbacks.py`

In `_customized_shortcuts()` function, add custom key combinations.

---

## Common Editing Scenarios

### Scenario 1: I want to add a new hotkey that performs a specific Android action
1. Edit `input/__init__.py` - Add new hotkey combination constant
2. Edit `input/controller.py` - Create handler for new hotkey
3. Edit `input/callbacks.py` - Implement the action logic
4. Edit `scrcpy_client/` - Add Android event serialization if needed

### Scenario 2: I want to change how the mouse moves on Android
1. Edit `input/callbacks.py` - Find `mouse_move_callback()`
2. Modify the calculation in `_compute_mouse_pointer_diff()`
3. Adjust `hid_event.py` if you need to change the HID report format

### Scenario 3: I want to disable clipboard sync by default
1. Edit `utils/config_manager.py`
2. Change `sync_clipboard: bool = False` in default config

### Scenario 4: I want to add a new language
1. Edit `utils/i18n.py`
2. Add new language code to detection logic
3. Update all `i18n(["English", "中文", "NewLang"])` calls throughout codebase

### Scenario 5: I want to package the app differently
1. Edit `setup.iss` - Modify Inno Setup installer script
2. Or create a PyInstaller spec file for single-file executable

---

## Testing Recommendations

After making changes:

1. **Test Wired Connection**: Connect via USB and verify basic functionality
2. **Test Wireless Connection**: Connect via Wi-Fi and verify pairing/connection
3. **Test Input Redirection**: 
   - Keyboard typing
   - Mouse movement
   - Mouse clicks
   - Scrolling
4. **Test Hotkeys**: Verify toggle and exit hotkeys work
5. **Test Edge Toggling**: If enabled, test all four edge positions
6. **Test Clipboard Sync**: Copy on PC → paste on Android and vice versa
7. **Test Settings**: Verify all settings persist and apply correctly

---

## Dependencies Graph

```
main.py
├── server/ (deploy servers)
│   ├── scrcpy_receiver.py
│   └── reporter_receiver.py
├── ui/ (GUI)
│   ├── connecting_window.py
│   ├── settings.py
│   ├── tray.py
│   └── fullscreen_mask.py
├── input/ (control loop)
│   ├── controller.py
│   ├── callbacks.py
│   └── edge_portal.py
├── scrcpy_client/ (Android protocol)
│   ├── inject_event.py
│   ├── hid_event.py
│   └── clipboard_event.py
└── utils/ (helpers)
    ├── adb_controller.py
    ├── config_manager.py
    ├── clipboard.py
    ├── logger.py
    └── network/
```

---

## Important Notes

1. **ADB Port 5038**: Uses custom port to avoid Android Studio conflicts
2. **Scrcpy Version 2.7**: The scrcpy-server binary is version 2.7
3. **Windows Only**: Currently designed for Windows (uses .exe ADB binaries)
4. **Input Suppression**: When `is_redirecting = True`, keyboard input is suppressed on PC
5. **Thread Safety**: Clipboard operations use locks for thread safety
6. **Socket Communication**: All Android communication happens via TCP sockets

---

## Further Resources

- [scrcpy project](https://github.com/Genymobile/scrcpy) - Original screen mirroring tool
- [ADB documentation](https://developer.android.com/tools/adb) - Android Debug Bridge
- [pynput documentation](https://pynput.readthedocs.io/) - Python input library

---

*This analysis was created to help you understand the codebase structure and know exactly what to edit for your desired modifications.*
