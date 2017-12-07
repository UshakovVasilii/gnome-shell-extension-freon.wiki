###  CPU temperature, voltage and fan RPM
* **lm_sensors** - command `sensors`, [wiki](https://wiki.archlinux.org/index.php/lm_sensors)

### Disk temperature
* **hddtemp** and **gnu-netcat** - command like `nc localhost 7634` or **udisks2**

### video card temperature
* **nvidia-settings** from NVIDIA
* **aticonfig** from Catalyst
* `optirun nvidia-smi -L` and `optirun nvidia-smi -q -d TEMPERATURE` commands for [Bumblebee](https://wiki.archlinux.org/index.php/Bumblebee) & NVIDIA

## For maintainers

required:
* `lm_sensors`
* `gnome-shell`

optional:
* `udisks2` - backend for S.M.A.R.T. temperature sensors
* `hddtemp` and `gnu-netcat` - disk monitoring alternative
* `nvidea` - NVIDEA card
*  `catalyst`- AMD card
*  `bumblebee` and `nvidea` for NVIDEA optimus

