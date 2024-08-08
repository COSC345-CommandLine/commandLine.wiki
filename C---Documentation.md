# C++ File Documentation

This page provides a detailed overview of the contents of `textBox.cpp`, including descriptions and explanations of each function.

## Table of Contents

- [Introduction](#introduction)
- [Function List](#function-list)
  - [populateBoxMiddle](#populateBoxMiddle1)
  - [renderBox](#renderBox1)
- [Function Details](#function-details)
  - [populateBoxMiddle](#populateBoxMiddle1-1)
  - [renderBox](#renderBox1-1)

## Introduction

This documentation covers the main functions defined in `textBox.cpp`. Each function is explained in detail, including its purpose, parameters, return values, and any important notes.

## Function List

### [populateBoxMiddle](#populateBoxMiddle1)

```cpp
std::vector<std::string> populateBoxMiddle(int boxWidth, int boxHeight, const std::string& content, std::string& borderChar);

### [renderBox](#renderBox1)

```cpp
void renderBox(int startX, int endX, int startY, int endY, std::string& text, std::string& borderChar) {

populateBoxMiddle is used in renderBox() to fill a text box for display with a given string. The string is centered in the box. A known issue is the string is concatenated if it becomes too long. Scroll-able text will be implemented in future versions.
