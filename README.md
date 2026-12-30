[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Platforms](https://img.shields.io/badge/platforms-TwinCAT_%7C_CODESYS_%7C_Python_%7C_C%2B%2B_%7C_RoboDK-lightgrey)
[![Documentation: Wiki](https://img.shields.io/badge/documentation-wiki-2ea44f?logo=github)](https://github.com/ThorstenBrach/SRCI/wiki)

# Standard Robot Command Interface (SRCI) – client and server implementations

> [!TIP]
> **New to SRCI?** The [technology page of PROFIBUS & PROFINET International](https://www.profibus.com/technologies/robotics-srci)
> explains what the standard is for. Our wiki shows [how it works](https://github.com/ThorstenBrach/SRCI/wiki/Concepts-Architecture)
> and has the [user manual](https://github.com/ThorstenBrach/SRCI/wiki).

> [!IMPORTANT]
> **Looking for the PLC library?** Up to November 2026 this repository contained the IEC 61131-3
> library. It now lives in **[SRCI_CLIENT_PLC](https://github.com/ThorstenBrach/SRCI_CLIENT_PLC)**, with all
> stars, releases, issues and its history. If you cloned this repository for the library, switch
> the remote once:
>
> ```bash
> git remote set-url origin https://github.com/ThorstenBrach/SRCI_CLIENT_PLC.git
> ```

<img src="https://raw.githubusercontent.com/wiki/ThorstenBrach/SRCI/images/SRCI_Logo.png" align="left" width="170" alt="SRCI">

The **Standard Robot Command Interface (SRCI)** lets a machine controller command an industrial or
collaborative robot through one vendor-neutral interface. Instead of learning the programming
language of every robot brand, you program the robot from your own application.

SRCI always has two sides. The **client** is your application: a PLC program, a Python script, a C++
program or ROS 2. The **server** belongs to the robot: it receives the commands and executes them.
Robot manufacturers deliver it with their controllers; for tests without a robot there is one for RoboDK here.

This page is the entry point to all projects. They are based on the specification V1.5.9.

<br clear="all">

## Clients

| Client | Description | Status | Project |
|---|---|---|---|
| **PLC** | IEC 61131-3 library for TwinCAT 3 and CODESYS 3.5 with 119 function blocks | available | [SRCI_CLIENT_PLC](https://github.com/ThorstenBrach/SRCI_CLIENT_PLC) |
| **Python** | The same function blocks for Python 3.12+ (`pip install srci-client`) | available | [SRCI_CLIENT_PY](https://github.com/ThorstenBrach/SRCI_CLIENT_PY) |
| **C++** | The same function blocks as C++17 library for Windows and Linux | available | [SRCI_CLIENT_CPP](https://github.com/ThorstenBrach/SRCI_CLIENT_CPP) |
| **Teach pendant** | Operate a robot in the browser: switch on, jog, teach points, run programs | available | [SRCI_CLIENT_PY_HMI](https://github.com/ThorstenBrach/SRCI_CLIENT_PY_HMI) |
| **ROS 2** | One `ros2_control` driver for every robot with an SRCI server | coming soon | – |
| **C#** | The same function blocks for .NET | coming soon | – |
| **Rust** | The same function blocks for Rust | planned | – |

The PLC library is the reference. The other client libraries are derived from it and use the same function blocks, parameters
and data types, so the wiki applies to all of them.

## Servers and bridges

| Server / bridge | Description | Status | Project |
|---|---|---|---|
| **SRCI Server for RoboDK** | RoboDK add-in: turns every simulated robot into an SRCI robot that your PLC, Python, C++ or ROS 2 program can control | available | [SRCI_SERVER_ROBODK](https://github.com/ThorstenBrach/SRCI_SERVER_ROBODK), [download](https://github.com/ThorstenBrach/SRCI_SERVER_ROBODK/releases) |
| **TCP/IP bridge** | A PLC connects TCP/IP clients (Python, C++) with a robot on PROFINET (TwinCAT and CODESYS) | available | [SRCI_SERVER_BRIDGE_TCP_IP](https://github.com/ThorstenBrach/SRCI_SERVER_BRIDGE_TCP_IP) |

The server for a real robot comes from the robot manufacturer. The
[SRCI Vendor Map](https://www.profibus.com/technologies/robotics-srci-standard-robot-command-interface/vendor-map)
of PROFIBUS & PROFINET International shows which manufacturers support SRCI.

## How the parts are connected

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/overview_dark.svg">
  <img src="images/overview.svg" width="880" alt="Clients: a PLC, or a PC with Python, C++, C#, Rust or ROS 2. Servers: a robot controller or RoboDK">
</picture>

## Try it without a robot

You need Windows, RoboDK and Python 3.12 or newer.

1. Install the [RoboDK add-in](https://github.com/ThorstenBrach/SRCI_SERVER_ROBODK#installation), open a station with a 6-axis robot
   and choose **SRCI > Start SRCI server**.
2. Install the Python client: `pip install srci-client`
3. Run this script. The first joint of the simulated robot moves to 30 degrees, the others to 0:

```python
from srci.api import SrciClient
from srci.fb import MC_EnableRobotFB, MC_GroupResetFB, MC_MoveAxesAbsoluteFB
from srci.transport import TcpTransport

with SrciClient(TcpTransport("127.0.0.1", 5000, 256, 256)) as client:
    client.wait_initialized()
    client.execute(MC_GroupResetFB())
    enable = client.enable(MC_EnableRobotFB())
    move = MC_MoveAxesAbsoluteFB()
    move.ParCmd.JointPosition.J1 = 30.0
    client.execute(move, timeout=120)
    client.disable(enable)
```

A new connection starts with a low speed, so the move can take a while.

Next steps: the [user manual](https://github.com/ThorstenBrach/SRCI/wiki) with all function blocks, and the
[user guide](https://github.com/ThorstenBrach/SRCI_SERVER_ROBODK/blob/main/docs/USER_GUIDE.md) of the RoboDK add-in.

## Quality

* The PLC library is tested with about 3,750 unit tests.
* The other client libraries are derived from the PLC library and have their own unit tests.
* All test cases are kept and documented in one common test case project.
* The Core profile has been run with robots of several manufacturers.

## License

The clients and the bridge are open source under the MIT license, see the license file of each repository. The RoboDK
add-in is free to use, also commercially, but its source code is not public, see its
[license](https://github.com/ThorstenBrach/SRCI_SERVER_ROBODK/blob/main/LICENSE.md).

## Disclaimer

This project is based on the SRCI technology of PROFIBUS and PROFINET International (PI), but it is
not an official publication of PI. It is a privately initiated project, created and maintained by
Thorsten Brach, and open to contributors. The use of PI technology only serves the interoperability
of the SRCI interface; there is no connection or partnership between this project and PI.

RoboDK is a registered trademark of RoboDK Inc. This project is not affiliated with RoboDK Inc.

---

[![Donate with PayPal](https://raw.githubusercontent.com/stefan-niedermann/paypal-donate-button/master/paypal-donate-button.png)](https://www.paypal.com/donate/?hosted_button_id=ERN6VH9WA95J6)
