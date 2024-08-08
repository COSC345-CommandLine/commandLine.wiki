

This document provides an overview and explanation of the functions defined in `textBox.cpp`.

## Table of Contents

[Introduction](#introduction)
- [populateBoxMiddle: `std::vector<std::string> populateBoxMiddle(int boxWidth, int boxHeight, const std::string& content, std::string& borderChar)`](#populateBoxMiddle)
- [renderBox: `void renderBox(int startX, int endX, int startY, int endY, std::string& text, std::string& borderChar)`](#function-int-myfunction2int-a-int-b)
- [Function: `std::string myFunction3(const std::string &input)`](#function-stdstring-myfunction3const-stdstring-input)

## Introduction

This file explains the functions in use in `textBox.cpp`. These are used to create a desired text box at any x or y coords on the screen (given the screen is large enough to accommodate). The text box can also be of a custom size. The main use for this is to display messages, rather than to take input.

## Function: `populateBoxMiddle`

**Signature:**
```cpp
std::vector<std::string> populateBoxMiddle(int boxWidth, int boxHeight, const std::string& content, std::string& borderChar);
```

**Description:**
populateBoxMiddle makes the box of given x and y lengths, then puts the inputted text in the center to be displayed

**Parameters:**
- boxWidth: the span of desired printable characters along the x coords of the command line (x length of box)
- boxHeight: the span of desired printable lines down the command line (y depth of box)
- content: String of desired content to be displayed inside the box
- borderChar: a nothing feature at the moment, but a potential to have different chars as border elements

## Function: `renderBox`
**Signature:**
```cpp
void renderBox(int startX, int endX, int startY, int endY, std::string& text, std::string& borderChar);
```

**Description:**
renderBox prints a box to screen at given x and y coords. The box is made using populateBoxMiddle, then printed to screen at the given coords.

**Parameters:**
- startX: X coord of the top left corner of the text box
- endX: X coord of the bottom right corner of text box
- startY: Y coord of the top left corner of the text box
- endY: Y coord of the bottom right corner of text box
- text: the desired text to be printed inside the box
- borderChar: a nothing feature at the moment, but a potential to have different chars as border elements