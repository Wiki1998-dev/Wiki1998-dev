<p align="center">
<picture>
<source media="(max-width: 600px)" srcset="images/hero-phone.webp">
<source media="(prefers-reduced-motion: reduce)" srcset="images/hero.webp">
<img src="images/hero-light.webp" width="100%" alt="Syed Waqar Ul Haq. I design the board and write its software. Circuit boards, firmware and Linux drivers.">
</picture>
</p>

<p align="center">
<a href="#pick-a-layer"><img src="images/button-projects.png" height="42" alt="See my projects"></a>&nbsp;
<a href="#get-in-touch"><img src="images/button-contact.png" height="42" alt="Get in touch"></a>
</p>

Hi, I'm Waqar, a freelance embedded systems engineer in Germany. I take electronics from the first sketch to software that runs. Alongside client work, I study Autonomy Technologies (M.Sc.) at FAU Erlangen-Nürnberg.

## How can I help?

<p align="center">
<a href="https://github.com/Wiki1998-dev/ARC-9#readme"><img src="images/new-device.webp" width="260" alt="Build a new device: from the idea to a board with its own firmware. Example: Bio Ring concept"></a>
<a href="https://github.com/Wiki1998-dev/stm32f103-usb-devboard#readme"><img src="images/better-board.webp" width="260" alt="Improve a board: I find the weak spot in layout or firmware and fix it. Example: my STM32 USB board"></a>
<a href="https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B#readme"><img src="images/machine.webp" width="260" alt="Upgrade a machine: add sensors that warn you before something breaks. Example: vibration monitor"></a>
</p>

## How I work

Four steps. Open one to see what you get.

<details>
<summary><b>1. We agree on what it must do</b></summary>
<br>

Inputs, size, power, cost, and how we will both know that it works. You get this in writing before I start, along with the decisions that are still open. My [reference manual](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/blob/main/docs/MCM-RM-002_Technical_Reference_Manual.pdf) for the vibration monitor shows how I write down a decision, the options I rejected and the price I paid.
</details>

<details>
<summary><b>2. I look for faults before you order parts</b></summary>
<br>

Schematic, layout rules and parts list are checked while a change still costs nothing. The [files of my STM32 board](https://github.com/Wiki1998-dev/stm32f103-usb-devboard/tree/main/hardware) show what goes to the manufacturer.
</details>

<details>
<summary><b>3. I build in small steps and test each one</b></summary>
<br>

A fault shows up the same day, not at the end. The vibration monitor runs [73 automated checks](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B#tests), from the clock calculation to the complete installed system.
</details>

<details>
<summary><b>4. You get everything</b></summary>
<br>

Schematics, layout, manufacturing files, source code with its history, and a manual that somebody else can follow. [This one](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/blob/main/docs/MCM-UM-002_User_Manual.pdf) covers wiring, settings and troubleshooting.
</details>

## Pick a layer

From the program down to the chip. Every layer opens the project behind it.

<p>
<a href="https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B#readme"><picture><source media="(max-width: 600px)" srcset="images/service-phone.webp"><img src="images/service.webp" width="100%" align="top" alt="Service: warns when a bearing starts to fail"></picture></a>
<a href="https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/tree/main/linux/driver"><picture><source media="(max-width: 600px)" srcset="images/kernel-phone.webp"><img src="images/kernel.webp" width="100%" align="top" alt="Linux kernel: a driver for 26,667 samples per second"></picture></a>
<a href="https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-STM32MP157#readme"><picture><source media="(max-width: 600px)" srcset="images/firmware-phone.webp"><img src="images/firmware.webp" width="100%" align="top" alt="Firmware: real time, side by side with Linux"></picture></a>
<a href="https://github.com/Wiki1998-dev/stm32f103-usb-devboard#readme"><picture><source media="(max-width: 600px)" srcset="images/pcb-phone.webp"><img src="images/pcb.webp" width="100%" align="top" alt="Board: my own design, drawn in KiCad"></picture></a>
<a href="https://github.com/Wiki1998-dev/x-heep-openroad-gds-project#readme"><picture><source media="(max-width: 600px)" srcset="images/silicon-phone.webp"><img src="images/silicon.webp" width="100%" align="top" alt="Silicon: a RISC-V chip, from code to layout"></picture></a>
</p>

**More projects**

- [**Bio Ring**](https://github.com/Wiki1998-dev/ARC-9) A smart ring concept: five sensors on one small four-layer board, with firmware.
- [**Panto**](https://github.com/Wiki1998-dev/Panto--Smart-Glasses) A study of smart glasses that show captions and have no camera.
- [**HAX-HMA**](https://github.com/Wiki1998-dev/HAX-HMA) A neural network on a small accelerator that can also show what it looked at.
- [**Failure analysis for vehicles**](https://github.com/Wiki1998-dev/Automotive-failure-analysis-agents) Eight local language-model agents examine a failure and write a report that can be traced back to its evidence.

## Find the fault

A real fault from the vibration monitor project, drawn as a small game. Look at the picture and click on your answer.

### The sensor lies still, but its values jump

<img src="images/fault-1.webp" width="100%" alt="Values of a still sensor: close to 2049, with single jumps of about 250 up and down">

The noise is only about 20 counts. Every now and then a value is off by about 250. Why?

<details>
<summary>Somebody bumps into the table</summary>
<br>

Not this time. A bump gives jumps of every size and rings for a while. These jumps last one sample and are always about the same size.
</details>

<details>
<summary>The supply voltage is noisy</summary>
<br>

A good first suspect, but no. Noise on the supply makes the whole line thicker. Here it is clean, except for single values.
</details>

<details>
<summary>The two bytes of a value come from different samples</summary>
<br>

**Found it.** The size of the jump gives it away: 256 is one step of the high byte. The value rests at 2049, which is `0x0801`, right next to `0x07FF`. If the high byte is from one sample and the low byte from the next, the result is wrong by almost 256.

The cure: both bytes must belong to the same sample. [See it in the code](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/blob/1dc70edbe679a52979ee762226dbba8890aa26b7/linux/tests/model/iis3dwb_model.c#L242)
</details>

<details>
<summary><b>Give me another one</b></summary>
<br>

### Fine when idle, wrong when busy

<img src="images/fault-2.webp" width="100%" alt="The clock of the bus: 10 MHz while the board is idle, 25 MHz while it is busy">

The driver asks for 10 MHz, the most this sensor can take. As soon as the Raspberry Pi has work to do, the bus runs at 25 MHz. Nobody changed the driver. Why?

<details>
<summary>The wires are too long</summary>
<br>

Long wires make the edges ugly, but they can't make a clock faster. The board itself sends 25 MHz.
</details>

<details>
<summary>The bus clock is made from another clock that changes with the load</summary>
<br>

**Found it.** The bus clock is the core clock divided by a fixed number. The driver looks up the core clock once, sees 200 MHz and divides by 20. Under load the core clock rises to 500 MHz, and 500 divided by 20 is 25.

The cure is one line in the boot configuration: `core_freq_fixed=1`. [Read the whole story in the manual](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/blob/main/docs/MCM-RM-002_Technical_Reference_Manual.pdf)
</details>

<details>
<summary>Another program changes the speed of the sensor</summary>
<br>

Possible in theory, but the driver owns the sensor, so no other program gets that far.
</details>

</details>

<details>
<summary><b>And the hard one</b></summary>
<br>

### It works after a restart, but never after a reboot

```text
reboot     Operation not permitted
restart    running
reboot     Operation not permitted
```

The service that reads the sensor may open this one device and nothing else. After every reboot it is locked out, until somebody restarts it by hand. Why?

<details>
<summary>The permission was written before the kernel knew the device</summary>
<br>

**Found it.** systemd turns "may open IIO devices" into a device number at the moment the service starts. After a reboot the kernel module for these devices isn't loaded yet, so there is no number, and the permission stays empty. By the time of a restart the module is there.

The cure: load the module first. [See the two lines in the service file](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/blob/1dc70edbe679a52979ee762226dbba8890aa26b7/service/config/mcmd.service#L5-L7)
</details>

<details>
<summary>The sensor needs longer to start</summary>
<br>

Then trying again would help, and the service tries again every few seconds. The message would be different too: "No such file", not "not permitted".
</details>

<details>
<summary>The user of the service lacks a permission</summary>
<br>

Close. But file permissions are the same before and after a restart, so they can't explain the difference.
</details>

</details>

## Experience

**Embedded Systems Designer, freelance** (since January 2026)<br>
Circuit boards and firmware for client projects.

**Elektrobit Automotive, Erlangen** (July 2023 to October 2025)<br>
I brought radar, cameras and GNSS receivers into a test vehicle and built a CAN logger to debug them. As a working student, I also wrote a Qt tool that compares vehicle logs. My master's thesis examined how five AI models use camera, radar and motion data.

**Embedded Design Engineer, KR Design House** (February 2021 to March 2022)<br>
Bare-metal STM32 drivers, boards in Altium, and hardware-in-the-loop tests with Jenkins.

<details>
<summary><b>Education</b></summary>
<br>

- **M.Sc. Autonomy Technologies**, FAU Erlangen-Nürnberg, since October 2026
- **M.Sc. Information and Communication Technology**, FAU Erlangen-Nürnberg, 2022 to 2026
- **B.Sc. Electrical Engineering**, University of Engineering and Technology, Taxila, 2016 to 2020

</details>

## What I use

| Area | Tools |
|---|---|
| **Linux** | Kernel drivers, device tree, Yocto, systemd, cross-compilation, Debian packages |
| **Firmware** | C and C++ on STM32, ESP32 and nRF, bare metal or FreeRTOS |
| **Hardware** | Schematics and layout in Altium and KiCad, bring-up with oscilloscope, logic analyzer and SWD |
| **Edge AI** | TensorFlow Lite Micro, CMSIS-NN, ONNX, INT8 models |
| **Automotive** | CAN, ADTF, GNSS, radar and camera integration |
| **Buses** | SPI, I2C, UART, CAN, BLE, Ethernet |
| **Testing** | QEMU, Renode, kernel sanitizers, hardware in the loop, CI |

## Get in touch

Do you have a device in mind, a board that misbehaves, or a position to fill? Tell me what it should do and what you already have. A rough idea is enough.

[**Write to me on LinkedIn**](https://www.linkedin.com/in/wiki1998-dev/) or [**visit my website**](https://wiki1998-dev.github.io/Wiki1998-dev/).
