<img width="100%" src="assets/waqar.jpg" alt="Syed Waqar Ul Haq · Embedded Software Engineer · Forchheim, Germany">

<p align="center">
  <a href="https://www.linkedin.com/in/wiki1998-dev/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="#selected-projects">Projects</a> &nbsp; · &nbsp;
  <a href="#experience">Experience</a> &nbsp; · &nbsp;
  <a href="#debug-lab">Debug lab</a>
</p>

<!-- Once GitHub Pages is live, add a link to the published URL in the navigation above. -->

I write **C and C++ firmware** for STM32 microcontrollers and build Linux drivers for sensors. At **Elektrobit Automotive**, I integrated radar, cameras, and GNSS receivers in a test vehicle and built a CAN logger to help debug them.

Today I design embedded systems for clients and study **Autonomy Technologies** at FAU Erlangen-Nürnberg.

## Selected projects

<table>
<tr>
  <td width="29%"><a href="https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B#readme"><img width="100%" src="assets/signal.svg" alt="Machine vibration monitor"></a></td>
  <td><a href="https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B#readme"><strong>Machine vibration monitor</strong> ↗</a><br>I built a Linux driver that streams <strong>26,667 samples per second</strong> to a service that flags early signs of bearing wear.<br><sub>Linux IIO &nbsp; · &nbsp; Raspberry Pi &nbsp; · &nbsp; SPI</sub></td>
</tr>
<tr>
  <td width="29%"><a href="https://github.com/Wiki1998-dev/stm32f-edge-ai-mnist"><img width="100%" src="assets/vision.svg" alt="STM32 digit recognition"></a></td>
  <td><a href="https://github.com/Wiki1998-dev/stm32f-edge-ai-mnist"><strong>STM32 digit recognition</strong> ↗</a><br>I wrote the camera driver and ran an INT8 model on an STM32F746G. The live pipeline processed <strong>15 frames per second</strong>.<br><sub>STM32F7 &nbsp; · &nbsp; INT8 &nbsp; · &nbsp; TFLite Micro</sub></td>
</tr>
<tr>
  <td width="29%"><a href="https://github.com/Wiki1998-dev/HAX-HMA"><img width="100%" src="assets/accelerator.svg" alt="Explainable AI on RISC-V"></a></td>
  <td><a href="https://github.com/Wiki1998-dev/HAX-HMA"><strong>Explainable AI on RISC-V</strong> ↗</a><br>I measured the cost of showing which pixels influenced a prediction. Grad-CAM added <strong>7.2% more cycles</strong> on ResNet-8 in simulation.<br><sub>RISC-V &nbsp; · &nbsp; Grad-CAM &nbsp; · &nbsp; Verilator</sub></td>
</tr>
</table>

<details>
<summary><strong>Five more projects</strong> · Firmware, PCB design, automotive diagnostics, and chip layout</summary>

- **[STM32 USB development board](https://github.com/Wiki1998-dev/stm32f103-usb-devboard#readme)** — A two-layer Cortex-M3 board with USB, a debug header, and accessible USART and I²C pins.
- **[Real-time vibration sensing](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-STM32MP157#readme)** — A second take on machine monitoring, with real-time firmware running alongside Linux on one chip.
- **[Automotive failure analysis](https://github.com/Wiki1998-dev/Automotive-failure-analysis-agents)** — Eight local AI agents examine a vehicle fault and produce a report that links conclusions to evidence.
- **[Pico radio telemetry](https://github.com/Wiki1998-dev/Rasp_pico_RFM69_transmission)** — A Raspberry Pi Pico sends readings from its internal ADC over an 868 MHz radio link.
- **[X-HEEP chip layout](https://github.com/Wiki1998-dev/x-heep-openroad-gds-project#readme)** — An open-source RISC-V design taken from its hardware description to a physical chip layout.

</details>

## Experience

**Embedded Systems Designer** · Freelance · Jan 2026 – Present  
I design PCBs and develop firmware for client projects.

**Elektrobit Automotive** · Erlangen · Jul 2023 – Oct 2025  
As a working student, I built a Qt tool to compare synchronized vehicle logs and deployed INT8 models on a Raspberry Pi. For my master’s thesis, I studied how five AI models used camera, radar, and inertial data.

**Embedded Design Engineer** · KR Design House · Feb 2021 – Mar 2022  
I wrote bare-metal STM32 drivers, designed boards in Altium, and set up hardware-in-the-loop tests with Jenkins.

<details>
<summary><strong>Tools and technologies</strong></summary>

| Area | What I use |
| --- | --- |
| Firmware | C, C++, STM32, FreeRTOS, ESP32, nRF |
| Embedded Linux | Kernel drivers, device tree, Yocto, systemd |
| Automotive | CAN, ADTF, GNSS, radar, camera integration |
| Edge AI | TensorFlow Lite Micro, CMSIS-NN, ONNX, INT8 |
| PCB and bring-up | Altium, KiCad, SPI, I²C, UART, SWD |
| Verification | Hardware-in-the-loop testing, QEMU, Renode, Jenkins |

</details>

<details>
<summary><strong>Education</strong></summary>

- **M.Sc. Autonomy Technologies** · FAU Erlangen-Nürnberg · Oct 2026 – Present
- **M.Sc. Information and Communication Technology** · FAU Erlangen-Nürnberg · Oct 2022 – Mar 2026
- **B.Sc. Electrical Engineering** · University of Engineering and Technology, Taxila · 2016 – 2020

</details>

## Debug lab

Three faults I tracked down while building the Raspberry Pi vibration monitor. Pick a cause to reveal the reasoning.

<details>
<summary><strong>01 &nbsp; Why does a still sensor jump?</strong></summary>

The reading hovers near 2,049. Noise is about 20 counts, yet a single sample sometimes jumps by nearly 256. What would you check first?

<img width="100%" src="assets/fault1.svg" alt="Why does a still sensor jump?">

<details>
<summary>A. A bump on the workbench</summary>

A bump would usually disturb several samples. Look at the size of each jump.

</details>

<details>
<summary>B. Noise on the power supply</summary>

Supply noise can disturb the baseline. Here, the repeated step size points to a digital boundary.

</details>

<details>
<summary>C. Two bytes read from different samples</summary>

**Correct.** The reading crosses from 0x07FF to 0x0801. Mixing one sample’s high byte with the next sample’s low byte shifts the result by about 256. Read both bytes from one coherent sample.

[Inspect the sensor model ↗](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/blob/1dc70edbe679a52979ee762226dbba8890aa26b7/linux/tests/model/iis3dwb_model.c#L242)

</details>

</details>

<details>
<summary><strong>02 &nbsp; Why does SPI speed up under load?</strong></summary>

The driver requests 10 MHz. The Pi sends 10 MHz at idle and 25 MHz when busy, with the same driver settings. What changed?

<img width="100%" src="assets/fault2.svg" alt="Why does SPI speed up under load?">

<details>
<summary>A. The wires became too long</summary>

Wire length affects signal integrity. It would not explain the Pi generating a faster clock.

</details>

<details>
<summary>B. The clock feeding the SPI divider changed</summary>

**Correct.** With a divider of 20, a 200 MHz core clock gives 10 MHz. When the core reaches 500 MHz, the bus reaches 25 MHz. I fixed the core frequency on this Pi setup.

[Read the technical reference ↗](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/blob/main/docs/MCM-RM-002_Technical_Reference_Manual.pdf)

</details>

<details>
<summary>C. Another process changed the sensor mode</summary>

The Pi generates the SPI clock. Trace it upstream from the controller.

</details>

</details>

<details>
<summary><strong>03 &nbsp; Why does a restart fix access?</strong></summary>

After a cold boot, the monitoring service cannot open the sensor. Restarting just the service restores access. Why?

```text
Boot      Operation not permitted
Restart   Running
Reboot    Operation not permitted
```

<details>
<summary>A. The service sets its device permissions before the IIO module loads</summary>

**Correct.** At boot, systemd resolves the device rule before the kernel has registered the IIO device class. Loading the module before starting the service gives the rule a device number to match.

[Check the service dependencies ↗](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/blob/1dc70edbe679a52979ee762226dbba8890aa26b7/service/config/mcmd.service#L5-L7)

</details>

<details>
<summary>B. The sensor needs more warm-up time</summary>

The service retries every few seconds. The failure persists until the service itself restarts.

</details>

<details>
<summary>C. The service user belongs to the wrong group</summary>

The same user succeeds after a restart. Look for something that changes during boot.

</details>

</details>

The monitor includes [73 automated checks](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B#tests), a [technical reference](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/blob/main/docs/MCM-RM-002_Technical_Reference_Manual.pdf), and a [user manual](https://github.com/Wiki1998-dev/Vibration-monitoring-of-rotating-machines-with-the-Raspberry-Pi-4-B/blob/main/docs/MCM-UM-002_User_Manual.pdf).

---

**[Connect on LinkedIn ↗](https://www.linkedin.com/in/wiki1998-dev/)** &nbsp; · &nbsp; [Browse all repositories](https://github.com/Wiki1998-dev?tab=repositories)
