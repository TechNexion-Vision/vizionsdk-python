# pyvizionsdk
pyvizionsdk is a software development kit for Python bindings wrapped from the original VizionSDK C++ implementation. It supports various versions of Python on different types of platforms.

## What is included in the repository
- `samples/` : Python samples project source code.
- `config/` : Configuration resources for TechNexion camera series, including:
  - **VxConfig**: A configuration file used by pyvizionsdk to recognize TechNexion camera series.
  - **VxExposure**: A YAML file defining the default minimum and maximum exposure time values for each sensor and resolution.
  - **route_config**: A folder containing media route YAML file templates.
  
## Supported Versions

- Python 3.8
- Python 3.9
- Python 3.10
- Python 3.11
- Python 3.12
- Python 3.13
- Python 3.14

## How to Install pyvizionsdk

#### `pip install` from the website directly
```
pip install pyvizionsdk --extra-index-url https://pypi.vizionsdk.com/root/pyvizionsdk/+simple/
```
⚠️ **Note for Linux:**  
If you intend to use the `pyvizion-ctl` tool, please ensure that `~/.local/bin` is included in your `PATH` environment variable.

From version 26.12.2, the Linux wheels no longer include libusb. Install the system libraries first, for example on Debian or Ubuntu:
```
sudo apt install libusb-1.0-0 libgstreamer1.0-0 libgstreamer-plugins-base1.0-0
```

#### [Windows x64](https://developer.technexion.com/docs/vision-software/vizionsdk/python/pyvizionsdk-installation#windows-x64)
- Windows 10 and 11 (64-bit)
#### [Linux x64](https://developer.technexion.com/docs/vision-software/vizionsdk/python/pyvizionsdk-installation#linux-x86_64)
- Ubuntu Desktop 20.04 ~ 26.04 (64-bit)
- UP Squared Pro 7000
#### [Linux ARM64](https://developer.technexion.com/docs/vision-software/vizionsdk/python/pyvizionsdk-installation#arm-aarch64)
- NVIDIA Jetson (JetPack6 or later)
- NXP-i.MX8MM, NXP-i.MX8MQ, NXP-i.MX8MP, NXP-i.MX93, NXP-i.MX95
- TI-TDA4VM, TI-AM62X, TI-AM62A-LP
- BeagleBoard
- Raspberry Pi 4, Raspberry Pi 5
- Synaptics SL2610
  
## Documents
- Github Pages: https://github.com/TechNexion
- VizionSDK Overview: https://developer.technexion.com/docs/vision-software/vizionsdk
- VizionSDK Python Installation: https://developer.technexion.com/docs/vision-software/vizionsdk/python/pyvizionsdk-installation
- VizionSDK API User Guide: https://developer.technexion.com/docs/category/vizionsdk-api

## License
pyvizionsdk and the samples in this repository are licensed under the [MIT License](LICENSE).

Third-party components, the `VxFx3Cyusb3.dll` plugin (Windows) and the camera firmware images that come with VizionSDK packages are not covered by the MIT License. See the [VizionSDK notice](https://github.com/TechNexion-Vision/vizionsdk/blob/main/NOTICE.md) for details.

## Related links
- [Technexion Main Page](https://www.technexion.com/)
