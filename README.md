# Soldered LaserDistanceSensor MicroPython Library

| ![VL53L1X ToF Laser Distance Sensor](https://soldered.com/cdn/shop/files/333064_featured-photo_9c57c0.jpg?v=1785145937&width=3840) |
| :--------------------------------------------------------------------------------------------------------------------------------: |
|                       [VL53L1X ToF Laser Distance Sensor](https://soldered.com/products/vl53l1x-tof-laser-distance-sensor) (SKU 333064)                        |

This time-of-flight sensor measures distance from 30mm to 4m using an invisible 940nm Class 1 laser, at up to 50Hz. It communicates over I2C (default address 0x29, programmable), supports a configurable Region of Interest (15°-27° field of view), and includes a Qwiic connector. Runs on 2.6V-3.5V with 6µA standby current.

## How to install

---

After [**installing the mpremote package**](https://docs.micropython.org/en/latest/reference/mpremote.html), install the library on your board using the following command:

```sh
  mpremote mip install github:SolderedElectronics/Soldered-LaserDistanceSensor-MicroPython-Library
```
Or, if you're running a Windows OS:

```sh
  python -m mpremote mip install github:SolderedElectronics/Soldered-LaserDistanceSensor-MicroPython-Library
```

### Repository Contents

- **VL53L1X.py** - MicroPython driver class
- **VL53L1X_config.py** - default sensor configuration/register data
- **package.json** - mip install manifest
- **/Examples** - continuous measurement, detailed measurement, and interrupt-driven measurement examples

### Hardware design

You can find hardware design for this board in the VL53L1X ToF Laser Distance Sensor hardware repository.

### Documentation

Access library documentation [here](https://docs.soldered.com).

### About Soldered

![Soldered Logo](https://raw.githubusercontent.com/SolderedElectronics/Soldered-Generic-Arduino-Library/dev/extras/Soldered-logo-color.png)

At Soldered, we design and manufacture a wide selection of electronic products to help you turn your ideas into acts and bring you one step closer to your final project. Our products are intented for makers and crafted in-house by our experienced team in Osijek, Croatia. We believe that sharing is a crucial element for improvement and innovation, and we work hard to stay connected with all our makers regardless of their skill or experience level. Therefore, all our products are open-source. Finally, we always have your back. If you face any problem concerning either your shopping experience or your electronics project, our team will help you deal with it, offering efficient customer service and cost-free technical support anytime. Some of those might be useful for you:

- [Web Store](https://www.soldered.com/shop)
- [Tutorials & Projects](https://soldered.com/learn)
- [Documentation](https://docs.soldered.com)

### Open-source license

Soldered invests vast amounts of time into hardware & software for these products, which are all open-source. Please support future development by buying one of our products.

Check license details in the LICENSE file. Long story short, use these open-source files for any purpose you want to, as long as you apply the same open-source licence to it and disclose the original source. No warranty - all designs in this repository are distributed in the hope that they will be useful, but without any warranty. They are provided "AS IS", therefore without warranty of any kind, either expressed or implied. The entire quality and performance of what you do with the contents of this repository are your responsibility. In no event, Soldered (TAVU) will be liable for your damages, losses, including any general, special, incidental or consequential damage arising out of the use or inability to use the contents of this repository.

## Have fun!

And thank you from your fellow makers at Soldered Electronics.
