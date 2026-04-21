# Overview
## Raspberry Pi RTPS Video Server
The project will expose a camera stream on a `Raspberry Pi` that will then be viewable as needed. This will be accomplished by implementing a custom Linux build utilizing `BuildRoot`, developing a application to expose a video stream, and then connecting to a video stream viewer.

## Goal and Motivation
The main motivation behind this project is to create something useful that enhances my understanding of the core concepts taught in this class. In this case a security camera feed that increases my knowledge of implementing custom linux to target hardware builds.

# Architecture
This project will utilize custom build Linux image flashed to an SD card and installed in a `Raspberry Pi`. The `Raspberry Pi` will interface with a camera and expose a video stream using a custom build application. The video stream will then be viewed over `ethernet/wifi`.

<img width="651" height="171" alt="ECE_Final_Project drawio" src="https://github.com/user-attachments/assets/a801f314-b844-430a-8d6f-4cd4406d2d91" />

# Target Build System
Plan to utilize `Buildroot` for this project.

# Hardware Platform
Raspberry Pi 3 and will source hardware.

# Open Source Projects Used
* [libcamera](https://libcamera.org/) - Used to verify working hardware.
* [Gstreamer](https://gstreamer.freedesktop.org/) - RTSP Server and Video Encoding.

# Previously Discussed Content
Plan on utilizing assignments covering `Buildroot` implementation.

# New Content
## Content Previously Covered in Course
* Buildroot build to target hardware

## Content Not Covered in Course
* Video streaming - gstreamer 
  * https://gstreamer.freedesktop.org/documentation/tutorials/basic/gstreamer-tools.html?gi-language=c
  * https://gstreamer.freedesktop.org/documentation/tutorials/basic/streaming.html?gi-language=c
* Integrating device into Home Assistant
  * https://www.home-assistant.io/docs/

# Shared Material
* [Assignment 4 Part 2 Instructions (BuildRoot)](https://www.coursera.org/learn/advanced-embedded-software-development/supplement/Nc1ya/assignment-4-part-2-instructions).
* [GStreamer Setup for Buildroot](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/GStreamer-Setup-for-Buildroot)
* [AESD RPi Buildroot Instructions](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)
* [Raspberry Pi Hardware Hints](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints)

# Source Code Organization
Application and Buildroot Repository will be hosted at [https://github.com/cu-ecen-aeld/final-project-jshargrave/](https://github.com/cu-ecen-aeld/final-project-jshargrave/)

# Schedule Page
Link to the [Schedule](https://github.com/users/jshargrave/projects/2/views/1?groupedBy%5BcolumnId%5D=270503209).

# Future Work
* Home Assistant Integration - See [Issue 3](https://github.com/jshargrave/final-project-jshargrave-buildroot/issues/3)

# Student Video Demos
[https://github.com/cu-ecen-aeld/final-project-jshargrave/wiki/Joseph-Hargrave-Final-Project-Video](https://github.com/cu-ecen-aeld/final-project-jshargrave/wiki/Joseph-Hargrave-Final-Project-Video)