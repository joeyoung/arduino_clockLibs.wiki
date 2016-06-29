# Welcome to the arduino_clockLibs wiki!

This repository has a set of library routines for accessing real-time clock chips in a 'standardized' way. That is, a simple set of functions to read the clock chip, set the clock time, set the alarm(s), etc. is nominally the same independent of which clock IC is being used.

The individual IC libraries thus all include functions to get the time, set the time, get the date, set the date, get/set alarm(s), etc., and they all use common data structures for time, date, alarm, etc. Thus to change a user program from using one RTC IC to another RTC IC usually consists of changing only the constructor to specify the RTC IC and then the access remains the same.

# 
