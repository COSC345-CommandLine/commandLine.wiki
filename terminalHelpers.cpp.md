This document provides an overview and explanation of the functions defined in `terminalHelpers.cpp`.

## Table of Contents

[Introduction](#introduction)
- [getFullScreenDimensions: `void getFullScreenDimensions()`](#getFullScreenDimensions)
- [hideCursor: `void hideCursor()`](#hideCursor)
- [clearWholeScreen: `void clearWholeScreen()`](#clearWhleScreen)
- [clearPartialScreen: `void clearPartialScreen(int startY, int endY)`](#clearPartialScreen)
- [setFullScreen: `void setFullScreen()`](#setFullScreen)
- [Function: `std::string myFunction3(const std::string &input)`](#function-stdstring-myfunction3const-stdstring-input)

## Introduction

This file explains the functions in use in `terminalHelpers.cpp`.



## getFullScreenDimensions: 

**Signature:**
```cpp
void getFullScreenDimensions();
```

**Description:**
Sets global parameters ***totalConsoleWidth*** and ***totalConsoleHeight***

**Parameters:**
- extern parameters in `terminalHelpers.hpp`




## hideCursor: 
**Signature:**
```cpp
void hideCursor();
```

**Description:**
Hides consoles cursor so when printing lines every main game loop it does not stutter about the screen.



## clearWholeScreen: 

**Signature:**
```cpp
void clearWholeScreen();
```

**Description:**
Removes all printed characters on the command line window. Doesn't actually clear though, but prints empty space.





## clearPartialScreen: 

**Signature:**
```cpp
void clearPartialScreen(int startY, int endY);
```

**Description:**
Clears screen for given lines (Y coords)

**Parameters:**
- startY: the Y coord for beginning clearing (the line to begin clearing from, clearing moves downwards)
- endY: the Y coord for ending clearing




## setFullScreen: 

**Signature:**
```cpp
void setFullScreen();
```

**Description:**
Maximizes the console window, include the standard Windows window frame

