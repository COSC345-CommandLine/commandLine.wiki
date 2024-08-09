This document provides an overview and explanation of the functions defined in `inputListener.cpp`.

## Table of Contents

[Introduction](#introduction)
- [chooseAndUseInput: `void chooseAndUseInput(char input, std::string& listenerType)`](#chooseAndUseInput)
- [Function: `std::string myFunction3(const std::string &input)`](#function-stdstring-myfunction3const-stdstring-input)

## Introduction

This file contains the main input processing for Escape Owheo.

## chooseAndUseInput: 

**Signature:**
```cpp
void chooseAndUseInput(char input, std::string& listenerType);
```

**Description:**
Changes the way the program listens and responds to input depending on the situation. Still cooking up this one.

**Parameters:**
- input: a recorded keystroke that is sent into the function to do different things depending on the keystroke
- listenerType: a variable to modify depending on what floor/room/puzzle you are doing, allowing for adaptable keyboard listeners

