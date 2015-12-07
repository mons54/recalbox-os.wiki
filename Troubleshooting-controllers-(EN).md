There are a few useful commands to get deives information that should be run in order to help finding solving problems :
- `cat /proc/bus/input/devices` to show a list of available devices
- `lsusb -v` to get USB peripherals information
- `for i in /dev/input/event*; do echo $i;udevadm info -q all -n $i;done` to get udev information on devices that were mapped to an event