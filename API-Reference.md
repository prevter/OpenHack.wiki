# OpenHack API Documentation
## Table of Contents
1. [Introduction](#introduction)
2. [Including the API](#including-the-api)
3. [API Reference](#api-reference)
4. [Examples](#examples)

## Introduction
The OpenHack API is a simple way to interact with the OpenHack mod menu.
It allows you to create custom menus, check current hack states, and more.

This API may be useful for developers who want to create custom mods that
require some form of user interaction and don't wish to create their own implementation.
It also may be useful as a way to debug or test your own mods, because you can
easily edit your settings using OpenHack GUI system.

## Including the API
### Geode (Recommended)
There are two ways to include the API in your mod:
1. Add the API as a dependency in your `mod.json` file. This way your mod will depend on OpenHack and won't work without it.
2. Use dynamic symbol loading (comes included with the API) to find the API functions at runtime. This way your mod will work even if OpenHack is not installed.

#### 1. Add as a dependency
To include the API in your mod, add the following to your `mod.json` (replace '2.2.2' with the latest version):
```json5
{
  // Your mod.json content
  // ...
  "dependencies": [
    {
      "id": "prevter.openhack",
      "version": ">=2.2.2",
      "platforms": ["windows"]
    }
  ]
}
```

#### 2. Use dynamic symbol loading
You can use the API without adding it as a dependency by using dynamic symbol loading.  
All you have to do is simply include the [header file](api/openhack.hpp) in your project (if you have Geode CLI installed, it will automatically include the header file for you).
```cpp
#define OPENHACK_OPTIONAL // This flag will include the API without adding it as a dependency
#include <prevter.openhack/api/openhack.hpp>
```

### Standalone
If you don't want to use Geode, you can download the API [header file](api/openhack.hpp) and include it in your project manually.
Then just include it in your project like this:
```cpp
#define OPENHACK_OPTIONAL // This flag will include the API with dynamic symbol loading
#include "path/to/openhack.hpp"
```

## API Reference


The API is a simple set of functions that you can use to interact with OpenHack.
Here is a list of all available functions:

### `bool openhack::isLoaded()`*
Returns `true` if OpenHack is loaded and the API is available.
> [!NOTE] 
> This function is only available if you include the API with dynamic symbol loading.
> If you include the API as a dependency, you can assume that OpenHack is loaded.

```cpp
if (!openhack::isLoaded()) {
    // Break or return out of the function, because OpenHack is not loaded
    return;
}
```

You're supposed to call this function before calling any other API functions to make sure that OpenHack is loaded.

### `bool openhack::isCheating()`
Returns `true` if user have any cheats enabled (e.g. auto safe mode is active).
```cpp
if (openhack::isCheating()) {
    // User is cheating
}
```

### `bool openhack::getSetting(const char* key)`
Returns `true` if the setting with the specified key is enabled.
```cpp
if (openhack::getSetting("level.noclip")) {
    // Noclip is enabled
}
```

### UI Functions
The following functions are used to use the OpenHack UI system to create custom windows and buttons.

### `void openhack::ui::label(char const* text)`
Draws a label with the specified text.
```cpp
openhack::ui::label("My Custom Label");
openhack::ui::label(fmt::format("Hello, {}!", "World").c_str());
```

### `void openhack::ui::width(float width = 0.f)`
Pushes the width of the next UI element.
```cpp
openhack::ui::width(200.f);
// The next UI element will have a width of 200 pixels
// Don't forget to call this function again with 0.f to reset the width 
// (may lead to memory leaks)
openhack::ui::width();
```

### `bool openhack::ui::inputFloat(char const* label, float* value, float min = FLT_MIN, float max = FLT_MAX, char const* format = "%.3f")`
Draws an input field for a float value.
```cpp
// somewhere in your code
float myValue = 0.f;

// in your draw callback
openhack::ui::width(120.f); // Set the width of the input field

// Create an input field for the value 
// with a minimum of 0 and a maximum of 100
if (openhack::ui::inputFloat("My Value", &myValue, 0.f, 100.f)) {
    // Value has changed
}

openhack::ui::width();
```

### `bool openhack::ui::inputText(char const* label, const std::string* value, int maxLength = 256, char const* placeholder = "")`
Draws an input field for a string value.
```cpp
// somewhere in your code
std::string myText = "Hello, World!";

// in your draw callback
openhack::ui::width(120.f); // Set the width of the input field

// Create an input field for the value
if (openhack::ui::inputText("My Text", &myText)) {
    // Text has changed
}

openhack::ui::width();
```

### `bool openhack::ui::button(char const* label, float widthScale = 0.f)`
Draws a button with the specified label.
```cpp
if (openhack::ui::button("My Button")) {
    // Button was clicked
}
```

### `bool openhack::ui::checkbox(char const* label, bool* value)`
Draws a checkbox with the specified label.
```cpp
// somewhere in your code
bool myValue = false;

// in your draw callback
if (openhack::ui::checkbox("My Checkbox", &myValue)) {
    // Checkbox was toggled
}
```

### `void openhack::ui::tooltip(char const* text)`
Adds a tooltip to the last UI element.
```cpp
openhack::ui::button("My Button");
openhack::ui::tooltip("This is a tooltip for the button");
```

### `void openhack::ui::createWindow(char const* title, std::function<void()> const& drawCallback)`
Creates a new UI window with the specified title and draw callback.
> [!WARNING]
> You should only call this function once! Calling it multiple times will create multiple windows.
> If you want to update the window content, you should use the draw callback function.
```cpp
openhack::createWindow("My Custom Window", []() {
    openhack::ui::label("Hello, World!");
    if (openhack::ui::button("My Button")) {
        FLAlertLayer::create(nullptr, "Button Clicked", "OK", nullptr, 0);
    }
    // You can use any other UI functions here...
});
```