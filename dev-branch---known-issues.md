Tested with 0x004e GCHD1 by tolga9009 (commit d179c2c):
* no support for composite
* no continous autodetect (the Elgato stays at the resolution, it first auto-detected, even if the input source changes resolution)
* device **sometimes** locks up, if stopping CLI with CTRL+C and restarting CLI. (successfully captured using Wireshark + usbmon)
* 576p over HDMI is broken

Tested with 0x005d GCHD2 by CodePanter (commit not specified):
* colorspace doesn't get auto-detected. Forcing colorspaces works though.