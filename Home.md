## Welcome to the OpenGEET_ECU_firmware wiki!

This wiki will cover the details of the operation of this firmware.



. Setup
. Main Loop
. Data Collection
. Logging
. Display
. Touch Interface
. PID Control


### Setup

### Main Loop

The main loop uses 'round-robin' style task scheduling.
Each task is checked in turn to see if the current time exceeds the timestamp for the next event for that task.
Task timestamps are incremented to maintain constant time interval, even if another task overlaps the scheduled start and delays execution.
Lengthy tasks are broken into smaller steps, and one step will be executed per main loop.

### Data Collection

. Vacuum (A0)
. Controls (A1-3)
. Temperature (SPI)
. RPM (INT0)

Each source has a different update interval. The data is stored in a record structure, sized to give 1 seconds worth of data from each source.
Data records are double buffered, so that data can be logged and collected simultaneously.
### Logging

### Display

### Touch Interface

### PID Control


