# pocketbeagle2-dtso
Collection of confirmed working dtso for my pocketbeagle2 based projects.
based on example providesd by Grippy98


# PocketBeagle 2 P2.01-P2.10 GPIO overlay

Configures P2.01-P2.10 as userspace GPIOs on the BeagleBoard Debian Trixie
2026-07-24 image.

## Install

Copy `pb2-p2-01-10-gpio.dtso` to `/boot/firmware/overlays`.

Compile it in place:

```sh
cd /boot/firmware/overlays

sudo dtc -@ -I dts -O dtb \
  -o pb2-p2-01-10-gpio.dtbo \
  pb2-p2-01-10-gpio.dtso
```

Back up and edit the boot configuration:

```sh
sudo cp /boot/firmware/extlinux/extlinux.conf \
  /boot/firmware/extlinux/extlinux.conf.pre-p2-gpio

sudo nano /boot/firmware/extlinux/extlinux.conf
```

Under `label microSD (default)`, add:

```text
    fdtoverlays /overlays/pb2-p2-01-10-gpio.dtbo
```

Reboot:

```sh
sudo reboot
```

Verify after reconnecting:

```sh
tr '\0' '\n' \
  </proc/device-tree/chosen/overlays/pb2-p2-01-10-gpio.kernel
```

Expected output:

```text
P2.01-P2.10 userspace GPIO
```

## GPIO names

| Header | libgpiod name |
|---|---|
| P2.01 | `P2.01(AD24)` |
| P2.02 | `P2.02/AIN6` |
| P2.03 | `P2.03(AB22)` |
| P2.04 | `P2.04` |
| P2.05 | `P2.05(C15)` |
| P2.06 | `P2.06` |
| P2.07 | `P2.07(E15)` |
| P2.08 | `P2.08` |
| P2.09 | `P2.09(A15)` |
| P2.10 | `P2.10` |

## Use

```sh
# Hold high until Ctrl-C
gpioset P2.04=1

# Toggle every 500 ms until Ctrl-C
gpioset --toggle 500ms,500ms P2.04=1

# Read as input
gpioget --numeric P2.04

# Quote names containing parentheses
gpioset 'P2.01(AD24)'=1
```

## Remove

```sh
sudo cp /boot/firmware/extlinux/extlinux.conf.pre-p2-gpio \
  /boot/firmware/extlinux/extlinux.conf
sudo reboot
```

GPIO is 3.3 V only. P2.02 cannot be used as AIN6 while this overlay is loaded.
