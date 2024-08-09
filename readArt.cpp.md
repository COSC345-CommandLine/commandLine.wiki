This document provides an overview and explanation of the functions defined in `readArt.cpp`.

## Table of Contents

[Introduction](#introduction)
- [readFileTo2DArray: `char** readFileTo2DArray(const std::string& filename, int &width, int &height)`](#readFileTo2DArray)
- [delete2DArray: `void delete2DArray(char** array, int height)`](#delete2DArray)
- [Function: `std::string myFunction3(const std::string &input)`](#function-stdstring-myfunction3const-stdstring-input)

## Introduction

This file contains the helper functions for loading in and deleting the ASCII art for display. Does not actually display the art.

## readFileTo2DArray: 

**Signature:**
```cpp
char** readFileTo2DArray(const std::string& filename, int &width, int &height);
```

**Description:**
Function reads given .txt file containing ASCII art into a 2D array for printing purposes

**Parameters:**
- filename: path to .txt file of ASCII art
- width: width of ASCII art (max amount of charactes in lines), stored globally, but calculated here
- height: height of ASCII file (amount of lines in art), stored globally but calculated here




## delete2DArray: 

**Signature:**
```cpp
void delete2DArray(char** array, int height);
```

**Description:**
Deletes a given 2D array for memory reasons

**Parameters:**
- array: stored array made previously using readFileTo2dArray
- height: the amount of lines needed to clear (y dimension of 2D array to control the loop for clearing array)

