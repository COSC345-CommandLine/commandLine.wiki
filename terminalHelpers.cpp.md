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
- extern prameters in `terminalHelpers.hpp`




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

**Parameters:**
- extern prameters in `terminalHelpers.hpp`




## clearPartialScreen: 

**Signature:**
```cpp
void clearPartialScreen();
```

**Description:**


**Parameters:**
- extern prameters in `terminalHelpers.hpp`




## setFullScreen: 

**Signature:**
```cpp
void setFullScreen();
```

**Description:**


**Parameters:**
- extern prameters in `terminalHelpers.hpp`
