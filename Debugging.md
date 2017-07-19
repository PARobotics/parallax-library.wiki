# Debugging

This library provides functionality to make debugging your code easier. Simply enable specific debugging modes when you want to receive detailed output, and disable it otherwise. 

## Usage

Enable debugging by writing `debug.debug = 1;` within your config.c (1 being on, and 0 being off). This enables all debugging outputs. 

If you want more fine control over what you want to be outputting, you can also write `debug.OPTION = 1;`. Current options include `debug.slew`, `debug.monitor`, `debug.remote`, `debug.wheel`, and `debug.sensors`. However, if `debug.debug` is enabled, all debugs will go off regardless of whether the individual options are disabled. 

These debugging flags can also be enabled / disabled dynamically, meaning that they can be turned off/on within your code.