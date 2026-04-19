# Overview

This page provides an overview of Joseph Hargrave's contribution to the AESD Final Project [Raspberry Pi Video Feed to Home Assistant](https://github.com/cu-ecen-aeld/final-project-jshargrave/wiki/Project-Overview)

# Video Outline
[Video Demo](https://drive.google.com/file/d/1QK3e4kbHWxctBOolp7aI8wmo6HacxcRP/view?usp=sharing)

The video demonstrates:
* Building buildroot image
* Flash to SD
* Verifying simple-rtsp-server running on target
* Viewing video stream through VLC

## Challenges
My most difficult challenge when implementing this project were:
* Buildroot package management
* Home Assistant Integration
* Hardware integration

## Lessons Learned
The most important topics I learned from this project were:
* Test everything that can be run natively first before running on target.
* Buildroot package dependencies are non-trivial and often takes more time to resolve than estimated.
* Video streams are unstable and easy to break.
* Test critical hardware components as soon as possible.