## Overview

This page provide's an overview of Juan Barragan contribution to the AESD Final Project

## Video Outline

See [Environmental Logger App](https://drive.google.com/file/d/1u6Wi0OIvE2kSUmdDPYbgWPmzvOMKKILp/view?usp=sharing)

The video demonstrates:

    The setup of the BME280 and Raspberry Pi
    The daemon program writing logs from bootup
    The command line interface interacting with the daemon program.

## Challenges

My most difficult challenges when implementing this project were:

    Challenge 1: Figuring out I2C support on the Raspberry Pi
      
The Buildroot configuration I started out with did not automatically include I2C support for an image. 
I had to figure out which packages were needed to enable I2C on the Pi. After I2C was enabled, I had to 
learn how to get my pi to recognize my sensor. This was done by creating an overlay for my sensor, and updating the board config files.

    Challenge 2: Development of the I2C driver
      
Developing the actual driver was a challenge as well. Luckily there were parts that were easier
due to us already implementing a driver in class, but figuring out the I2C communication code took some
time, reading the kernel documentation, and plenty of testing.

## Lessons Learned

The most important topics I learned from this project were:

    Lesson 1: Always properly read datasheets
      
As I was developing my driver, I was logging incorrect readings for my pressure data.
After many hours of debugging and comparing my results with the results of the built in Buildroot
driver for the BME280 sensor, I realized I was using the wrong conversion factor for pressure. This is
because the Bosch SensorAPI has defined scaling for different variable types, and I was using the conversion 
factor that was improper for my data. Reading the datasheet more clearly would have saved me hours of debugging time.

    Lesson 2: Always pay attention to kernel version
    
As I was developing my driver, I ran into issues where certain function headers (.probe and .remove) would throw errors because
the function declaration would be different depending on the kernel version it's being compiled on. I would have
scenarios where my kernel would compile on my VM but not through buildroot, and vice versa.

