# Troubleshooting

## Windows

### Error: libusb_open() failed with LIBUSB_ERROR_NOT_SUPPORTED

If you encounter the above error from OpenOCD when uploading, make sure your JLink device is using the WinUSB libusb driver. I used [Zadig](https://zadig.akeo.ie/) to do this on my Windows 10 install.

### JTAG-DP STICKY ERROR

If you get an error similar to the one shown below, you may need to add `transport select swd` to your jlink.cfg file. 

```Error: JTAG scan chain interrogation failed: all ones
Error: Check JTAG interface, timings, target power, etc.
Error: Trying to use configured scan chain anyway...
Error: rtl8710.cpu: IR capture error; saw 0x0f not 0x01
Error: Invalid ACK (7) in DAP response
Error: JTAG-DP STICKY ERROR
Error: Invalid ACK (7) in DAP response
Error: JTAG-DP STICKY ERROR
```

### embedded:startup.tcl Error

If you get an error similar to this:

```embedded:startup.tcl:21: Error: target requires -dap parameter instead of -chain-position!
in procedure 'script'
at file "embedded:startup.tcl", line 60
in procedure 'target' called at file "C:\Users\Peter\AppData\Local\Arduino15\packages\padiiotstamp\tools\openocd_tools\0.0.1\rtl8710.ocd", line 35
in procedure 'ocd_bouncer'
at file "embedded:startup.tcl", line 21
the selected serial port at file "embedded:startup.tcl", line 21
does not exist or your board is not connected
```

You are probably running a version of OpenOCD that is not compatible. I have found the following versions to work or not work: 

**Working: **
* OpenOCD 0.10.0 [2017-08-21]
* OpenOCD 0.10.0 [2017-06-09]
* OpenOCD 0.9.0+ [2016-09-01]

**Not working:**
* OpenOCD 0.10.0 [2018-11-30]
* OpenOCD 0.10.0 [2018-07-28]
