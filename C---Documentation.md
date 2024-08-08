# C++ File Documentation

This page provides a detailed overview of the contents of `textBox.cpp`, including descriptions and explanations of each function.

## Table of Contents

- [Introduction](#introduction)
- [Function List](#function-list)
  - [populateBoxMiddle](#function1)
  - [renderBox](#function2)
- [Function Details](#function-details)
  - [populateBoxMiddle](#function1-1)
  - [renderBox](#function2-1)

## Introduction

This documentation covers the main functions defined in `textBox.cpp`. Each function is explained in detail, including its purpose, parameters, return values, and any important notes.

## Function List

### [populateBoxMiddle](#function1-1)

```cpp
void populateBoxMiddle(int boxWidth, int boxHeight, const std::string& content, std::string& borderChar);

### [renderBox](#function2-1)

populateBoxMiddle is used in renderBox() to fill a text box for display with a given string. The string is centered in the box. A known issue is the string is concatenated if it becomes too long. Scroll-able text will be implemented in future versions.
