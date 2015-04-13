###  CPU temperature, voltage and fan RPM
* **lm_sensors** - command `sensors`

### Disk temperature
* **hddtemp** and **gnu-netcat** - command like `nc localhost 7634` or **udisks2**

### video card temperature
* **nvidia-settings** from NVIDIA
* **aticonfig** from Catalyst
* `optirun nvidia-smi -L` and `optirun nvidia-smi -q -d TEMPERATURE` commands for [Bumblebee](https://wiki.archlinux.org/index.php/Bumblebee) & NVIDIA