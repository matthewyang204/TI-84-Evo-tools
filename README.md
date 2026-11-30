<img width="128" alt="main-icon" src="https://github.com/user-attachments/assets/93166f80-b154-4886-9a1a-9d29b8bf64c5" />

# TI-84 Evo Tools

<img width="500" alt="image" src="https://github.com/user-attachments/assets/d0ed62ae-f211-4083-8d99-a99bc20a5575" />

This is a native desktop application for working with a TI-84 Evo over USB. It can
capture the calculator screen, inspect and delete device files, and send
TI-BASIC or Python programs. The interface is built with standard Qt Quick Controls;
USB communication, Kermit file transfers, directory parsing, file conversion, and
screen decoding are implemented in Rust for speed and efficiency.

This project is not affiliated with or endorsed by Texas Instruments.

## Current features

- Capture the 320 x 240 calculator screen with or without the cursor.
- Automatically repeat captures at intervals from `0.01` to `300` seconds.
  The controls step by `0.25` seconds and also accept a typed value. Very short
  intervals can make the calculator or USB connection unresponsive, so the UI
  displays a warning below `0.25` seconds and prevents overlapping requests.
- List calculator variables with their display name, token name, size, type,
  version, and RAM/archive location.
- Delete one selected variable after confirmation without clearing all RAM.
- Send native TI-84 Evo `.8xp2` programs while preserving their memory target.
- Convert UTF-8 `.py` source into a native Evo Python program and send it to
  RAM. Program names must contain one to eight ASCII letters or digits, starting with a letter.
- Run lower-level USB and resource probes from the command line.
- Decode a previously saved raw directory response without a calculator.

## Supported hardware and files

The implementation targets the TI-84 Evo's CDC serial port (USB vendor/product
ID `0451:e018`) and exchanges Kermit packets at 115200 baud, 8 data bits, no
parity, and 1 stop bit. It picks the calculator's serial port by USB identity
when available, then confirms it with a Kermit initialization ACK.

| Item | Support |
| --- | --- |
| TI-84 Evo screen capture | Yes |
| TI-84 Evo directory listing and individual deletion | Yes |
| TI-BASIC Evo `.8xp2` programs | Yes |
| UTF-8 `.py` source | Converted to an Evo Python variable (type 15) |
| Legacy `.8xp` files | No; they are rejected before USB is opened |
| Other TI calculator models | Not tested or supported |
| Raw flash/ROM dumping | No; the exposed Evo protocol has no known dump operation |
| OS installation or restoration | No |

Malformed and unsupported files are rejected before a transfer begins. Python
source must be valid UTF-8 and must fit the native
format's 24-bit source-length field.

## Requirements
- Windows 10 or later, macOS 11 Big Sur or later (I believe Catalina also works), and Linux 4.x or later (for binaries)
- Unsupported but potentially working operating systems include FreeBSD and Haiku OS, but no binaries are provided
- If not Linux, your user needs to be in the `dialout` or equivalent serial device access group

## Building
The build instructions are in [BUILDING.md](Building.md).

## Installing
On Windows, the installer can be downloaded from the Releases and installed. If you created an installer, you can use that too.

On macOS, ZIP archives containing the application bundle can be downloaded from the Releases and copied to your desired directory. If you encounter issues with unknown/invalid developer, make sure to either run `xattr -cr "TI-84 Toolbox.app"`
in the directory you extracted the application to or use `sudo spctl --master-disable` to disable Gatekeeper.

On Linux, ZIPs are provided and can be extracted. The top-level script called `ti-evo-tools` is the launcher used to
start the program.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
