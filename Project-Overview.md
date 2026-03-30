# Overview
## Raspberry Pi Video Feed to Home Assistant
The project will expose a camera stream on a `Raspberry Pi` that will then be integrated into a `Home Assistant` to be viewed as needed. This will be accomplished by implementing a custom Linux build utilizing `BuildRoot`, developing a application to expose a video stream, and then connecting `Home Assistant` to that video stream.

## Goal and Motivation
The main motivation behind this project is to create something useful that enhances my understanding of the core concepts taught in this class. In this case a security camera feed that increases my knowledge of implementing custom linux to target hardware builds.

# Architecture
This project will utilize custom build Linux image flashed to an SD card and installed in a `Raspberry Pi`. The `Raspberry Pi` will interface with a camera and expose a video stream using a custom build application. The video stream will then be displayed in `Home Assistant` over `ethernet/wifi`.

![Alt text](ECE_Final_Project.drawio.png)

# Target Build System
Plan to utilize `Buildroot` for this project.

# Hardware Platform
Raspberry Pi 3 and will source hardware.

# Open Source Projects Used
* [Home Assistant](https://www.home-assistant.io/) - Used to integrate and view the video stream.
* [libcamera](https://libcamera.org/) - Library for video stream.

# Previously Discussed Content
Plan on utilizing assignments covering `Buildroot` implementation.

# New Content
## Content Previously Covered in Course
* Buildroot build to target hardware

## Content Not Covered in Course
* Video streaming
* Integrating device into Home Assistant

# Shared Material
Will reference past `Buildroot` assignments specifically [Assignment 4](https://www.coursera.org/learn/advanced-embedded-software-development/supplement/Nc1ya/assignment-4-part-2-instructions).

# Source Code Organization
Buildroot Repository will be hosted at [https://github.com/jshargrave/final-project-jshargrave-buildroot](https://github.com/jshargrave/final-project-jshargrave-buildroot)

ApplicationX code will be hosted in a repository at [https://github.com/cu-ecen-aeld/final-project-jshargrave](https://github.com/cu-ecen-aeld/final-project-jshargrave)

# Schedule Page
Link to the [Schedule](https://github.com/users/jshargrave/projects/2/views/1?groupedBy%5BcolumnId%5D=270503209).
