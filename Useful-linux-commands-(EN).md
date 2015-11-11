### Check the CPU temp:
To check the CPU temp execute the following command:
<br>`cat /sys/class/thermal/thermal_zone0/temp`
<br>Then divide the result by 1000 to get the temp in Celcius.

### Check the current overclocking applied values:
To check the overclock values, execute the following command:
`cat /boot/config.txt`
<br>The parameters are at the end of the file.
<br>I.e.:<br>
`arm_freq=1050<br>
core_freq=525<br>
sdram_freq=480<br>
force_turbo=0<br>
over_voltage=4<br>
over_voltage_sdram=2<br>
gpu_freq=350<br>
`