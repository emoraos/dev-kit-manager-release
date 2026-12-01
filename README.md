# EmoraOS Dev Kit Manager

EmoraOS Dev Kit Manager connects the 2.4G Receiver, LED Module and RMC Module. See [installation and prerequisites](https://developers.finnox.cn/docs/emoraos/install) and download the matching installer from [GitHub Releases](https://github.com/emoraos/dev-kit-manager-release/releases). Repository access requires an invited GitHub account.

| System | Installer |
| --- | --- |
| Ubuntu amd64 | `EmoraOS-Dev-Kit-Manager-<version>-Ubuntu-amd64.deb` |
| Windows x64 | `EmoraOS-Dev-Kit-Manager-<version>-Windows-x64.exe` |

Both installers include a private Python runtime, the device worker, LED Studio and RMC Studio. Device discovery, self-tests and the bundled examples use the installed runtime automatically. Configure a reachable MQTT broker in Manager. You can install Mosquitto to run a local broker or use an existing broker. On Ubuntu, installing the DEB with apt resolves the declared system libraries and media tools. The physiological inference example also uses a compatible remote service.

The installer includes the **EmoraOS Dev Kit Manager Python SDK** and Paho MQTT under `examples/sdk-wheels/`. On Ubuntu the installed directory is `/usr/lib/EmoraOS Dev Kit Manager/examples/sdk-wheels`. On Windows open `examples\sdk-wheels` under your Manager installation directory.

To develop your own Python application, activate a Python 3.10+ virtual environment and run the following from the wheel directory.

```sh
python -m pip install --no-index --find-links . "emoraos-manager==0.4.3"
python -c "from emoraos_manager import Client; print(Client.__name__)"
```

Use an access file from the target Manager and keep its service running. See the [MQTT interface overview](MQTT.md).

## Example source

- [LED Studio 0.3.68](https://github.com/emoraos/devkit-example-led-studio/tree/v0.3.68)
- [RMC Studio 0.4.8](https://github.com/emoraos/devkit-example-rmc-studio/tree/v0.4.8)

## Open source components

The Python SDK, LED Studio and RMC Studio use the MIT license. The SDK wheel carries its license. The Studio resources contain their license and third-party notices. Eclipse Paho MQTT for Python is available under EPL-2.0 or EDL-1.0. See the installed `third-party/` directory and the Paho wheel for its notices.
