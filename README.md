# Framework RISC-V Mainboard 
This repository mainly contains technical documentation and manuals for the Framework RISC-V mainboard.

## Release notes
<table>
<thead>
  <tr>
    <th>Version</th>
    <th>Status</th>
    <th>Latest Release</th>
    <th>Release Date</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>

<tr>
    <td>FML13V05</td>
    <td><code>TBD</code></td>
    <td>TBD</td>
    <td>TBD</td>
    <td>DC-ROMA RISC-V Mainboard  III for Framework（K3）</td>
  </tr>
  
  <tr>
    <td>FML13V03</td>
    <td><code>Active</code></td>
    <td><a href="https://github.com/DC-DeepComputing/fml13v03/releases/tag/V1.0">v1.0-release</td>
    <td>2025-11-10</td>
    <td>DC-ROMA RISC-V Mainboard II for Framework（DC-ROMA RISC-V AI PC）</td>
  </tr>
  
  <tr>
    <td rowspan="2">FML13V01</td>
    <td><code>Maintenance</code></td>
    <td><a href="https://canonical-ubuntu-boards.readthedocs-hosted.com/en/latest/how-to/deepcomputing-fml13v01/#install-ubuntu-on-the-deepcomputing-fml13v01">Ubuntu Server 25.04</a></td> 
    <td>2025-5-20</td>
    <td>Install Ubuntu Server on the DC-ROMA RISC-V Mainboard I for Framework Laptop 13</td>
  </tr>
  <tr>
    <td><code>Maintenance</code></td>
    <td><a href="https://github.com/DC-DeepComputing/fml13v01/releases">v1.2-release</a></td> 
    <td>2025-6-20</td>
    <td>DC-ROMA RISC-V Mainboard I for Framework Laptop 13</td>
  </tr>
</tbody>
</table>

## [FML13V05 （New！）](https://github.com/DC-DeepComputing/Framework/tree/main/FML13V05)
Some Technical Documents: Click filenames to navigate to their locations.
- [DC-ROMA RISC-V Mainboard III EC Upgrade Guide](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V05/DC-ROMA%20RISC-V%20Mainboard%20III%20EC%20Upgrade%20Guide.pdf)

- [How to Install an Image System on an SSD (e.g. Ubuntu)](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V05/How%20to%20Install%20an%20Image%20System%20on%20an%20SSD%20(e.g.%20Ubuntu).pdf)
  
- [Use the Titanflasher tool to flash the SSD image onto the DC-ROMA RISC-V Mainboard III](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V05/Use%20the%20Titanflasher%20tool%20to%20flash%20the%20SSD%20image%20onto%20the%20DC-ROMA%20RISC-V%20Mainboard%20III.pdf)

### Before the first system update (Ubuntu image)
The image runs DeepComputing's `6.18.3-fml13v05` kernel. A normal `apt full-upgrade` also installs Ubuntu's generic 7.0 kernel, which is built without SpacemiT support (`CONFIG_ARCH_SPACEMIT` is not set). Automatic updates are enabled in the image, so hold the generic kernel packages before the board goes online:

```
sudo apt-mark hold linux-generic linux-image-generic linux-headers-generic
```

`apt-mark showhold` lists the held packages. To undo it, run the same command with `unhold`.

## [FML13V03 ](https://github.com/DC-DeepComputing/Framework/tree/main/FML13V03)

Some Technical Documents: Click filenames to navigate to their locations.

- [DC-ROMA RISC-V AI PC, RISC-V Mainboard II with Cooler Maste Case User Guide.pdf](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V03/DC-ROMA%20RISC-V%20AI%20PC%2C%20RISC-V%20Mainboard%20II%20with%20Cooler%20Maste%20Case%20User%20Guide.pdf)

- [How to Install an Image System on an SSD (e.g. Ubuntu)](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V03/How%20to%20Install%20an%20Image%20System%20on%20an%20SSD%20(e.g.%20Ubuntu).pdf)

- [Debug Expansion Card (UART_EC-S_USB-C) Product Manual](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V03/Debug%20Expansion%20Card%20(UART_EC-S_USB-C)%20Product%20Manual.pdf)

- [DC-ROMA RISC-V Mainboard II AI Model User Guide (Ubuntu AI Image)](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V03/DC-ROMA%20RISC-V%20Mainboard%20II%20AI%20Model%20User%20Guide%20(Ubuntu%20AI%20Image).md)

- [DC-ROMA RISC-V AI PC, RISC-V Mainboard II NPU Memory Adjustment Instructions](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V03/DC-ROMA%20RISC-V%20AI%20PC%2C%20RISC-V%20Mainboard%20II%20NPU%20Memory%20Adjustment%20Instructions.md)

- [Getting Started with KVM Virtualization on the DC-ROMA RISC-V AI PC](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V03/Getting%20Started%20with%20KVM%20Virtualization%20on%20the%20DC-ROMA%20RISC-V%20AI%20PC.md)

- [DC-ROMA RISC-V AI PC VLC-STT Demo](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V03/DC%20ROMA%20RISC-V%20AI%20PC%20VLC-STT%20Demo.md)

- [DC-ROMA RISC-V AI PC Install AI Models(Deepseek-7B) Guide](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V03/DC-ROMA%20RISC-V%20AI%20PC%20Install%20AI%20Models(Deepseek-7B)%20Guide.md)
- [DC-ROMA RISC-V AI PC Docker Demo ](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V03/DC%20ROMA%20RISC-V%20AI%20PC%20Docker%20Demo.md)

## [FML13V01](https://github.com/DC-DeepComputing/Framework/tree/main/FML13V01) 
Some Technical Documents: Click filenames to navigate to their locations.

- [Ubuntu System Installation Guide](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/Ubuntu%2024.04%20Installation%20on%20the%20DC-ROMA%20RISC-V%20Mainboard.pdf)
  
- [Fedora System Installation Guide](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/Fedora%2041%20Installation%20on%20the%20DC-ROMA%20RISC-V%20Mainboard.pdf)

- [Framework Laptop Serial Port Connection Guide](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/Framework%20Serial%20Port%20Connection%20Guide.pdf)

- [DC-ROMA RISC-V Mainboard Replacement Guide](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/DC-ROMA%20RISC-V%20Mainboard%20Replacement%20Guide.pdf)

- [DC-ROMA RISC-V Mainboard Interface Overview](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/DC-ROMA%20RISC-V%20Mainboard%20Interface%20Overview.pdf)

- [DC-ROMA RISC-V Mainboard Interface Compatibility List](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/DC-ROMA%20RISC-V%20Mainboard%20Interface%20Compatibility%20List%20.pdf)

- [Cooler Master Mainboard Case Quick Start Guide](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/Cooler%20Master%20Mainboard%20Case%20Quick%20Start%20Guide.pdf)

- [Cooler Master Troubleshooting Guide](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/Cooler%20Master%20Troubleshooting%20Guide.pdf)

- [User Guide for DC-ROMA RISC-V Mainboard I with Cooler Maste Case](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/User%20Guide%20for%20DC-ROMA%20RISC-V%20Mainboard%20I%20with%20Cooler%20Maste%20Case.pdf)

- [Framework Laptop 13 Troubleshooting Procedure Guide](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/Framework%20Laptop%2013%20Troubleshooting%20Procedure%20Guide.pdf)

- [Debug Expansion Card (UART_EC-S_USB-C) Product Manual](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/Debug%20Expansion%20Card%20(UART_EC-S_USB-C)%20Product%20Manual.pdf)

- [How to Replace the Kernel with DC-Linux on DC-ROMA RISC-V Mainboard for Framework Laptop 13](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/How%20to%20Replace%20the%20Kernel%20with%20DC-Linux%20on%20DC-ROMA%20RISC-V%20Mainboard%20for%20Framework%20Laptop%2013.pdf)

- [DC-ROMA RISC-V Mainboard (Early Access Edition) for Framework Laptop 13 EC Firmware Flashing Instructions](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/DC-ROMA%20RISC-V%20Mainboard%20(Early%20Access%20Edition)%20for%20Framework%20Laptop%2013%20EC%20Firmware%20Flashing%20Instructions.pdf)
  

## [FML13V01/AppsForDeveloper/Ubuntu/README.md](https://github.com/DC-DeepComputing/Framework/blob/main/FML13V01/AppsForDeveloper/Ubuntu/README.md)
Some applications apt-get install notes for ubuntu
- Firefox
- Chromium
- LibreOffice
- MPV
