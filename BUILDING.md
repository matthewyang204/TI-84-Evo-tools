## Building TI-84 Calculator Toolbox
To build TI-84 Calculator Toolbox, you will need a working Rust toolchain, C++ compiler, the Qt 6 development libraries, and the source code.

### Building on Linux
The official Linux build of this program is built on a reasonably old version of Ubuntu. It is built on Ubuntu 20.04 Focal, with glibc 2.31 and Qt 6.5.3. The Qt libraries are installed from the official installer; the QML and Qt Quick components are the primary requirements. Additionally, if you are deploying a build of this program to run on a different system, your container/VM/computer must be capable of running AppImages. If the build system is a Docker container, it must not exit the moment the shell is closed (you will see this later!), so please use a `sleep infinity` or similarly idle PID 1 command when creating your container.

The following commands can be used to install all the required system packages onto a fresh container:
```bash
apt update

apt install -y \
    build-essential \
    sudo \
    git \
    openssh-client \
    curl \
    wget \
    pkg-config \
    libudev-dev \
    libxcb1-dev \
    libxcb-cursor-dev \
    libxcb-image0-dev \
    libxcb-keysyms1-dev \
    libxcb-randr0-dev \
    libxcb-render-util0-dev \
    libxcb-shape0-dev \
    libxcb-shm0-dev \
    libxcb-sync-dev \
    libxcb-xfixes0-dev \
    libxcb-xinerama0-dev \
    libxcb-xkb-dev \
    libxkbcommon-dev \
    libxkbcommon-x11-dev \
    libx11-dev \
    libx11-xcb-dev \
    libgl1-mesa-dev \
    libxcb-icccm4 \
    fuse \
    libfuse2 \
    kmod \
    nano \
    tmux \
    patchelf
```
Please use `sudo` as necessary, if you are building on your daily system. If you are building in a container, run them as root.

After this, you will need to use the Qt Online Installer, or if it's a container, mount a Qt installation, to continue, and add it to PATH.

Afterwards, install the Rust toolchain:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
Run the installer with the default configuration. After installation, you may need to restart your shell or run `source $HOME/.cargo/env` to add the Rust toolchain to your PATH (I told you so about not using the shell as the PID 1 command in your container!).

Afterwards, you can just clone the source code (or get a tarball), enter the directory, add your Qt installation to PATH, and build it:
```bash
QMAKE=<path/to/qmake> ./build-linux.sh
```

### Building on Windows
The official Windows build of this program is built with the Visual Studio 2019 toolchain and Qt 6.5.3, using the latest Rust toolchain (Rust v1.99.1 as of the time of writing this).

Requirements:
- A working C++ and linker toolchain (MSVC recommended due to the fact that MinGW might have linking issues later)
    - VS 2019 or later is recommended, but I believe VS 2015 can also work
- Qt 6.x SDK
- Rust toolchain with 2024 Edition support
- If building the installer, Inno Setup 6 or later

After having installed the components above, open a fresh non-Administrator Command Prompt. If you are using Visual Studio
(as is supported), source the vcvarsall.bat for your installation. For example, the following loads the Visual Studio 2019
Community x64 environment:
```
"C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" x64
```
If you are using MinGW, load it the way you usually would (probably at a bash prompt instead)

Now add your Qt installation to PATH and also set the QMAKE variable to point to your given QMAKE. For example,
```
set PATH=C:\Qt\6.5.3\msvc2019_64\bin;%PATH%
set QMAKE=C:\Qt\6.5.3\msvc2019_64\bin\qmake.exe
```
loads the Qt installation at C:\Qt for version 6.5.3 with the VS2019 64-bit toolchain.

Now to build, navigate to the directory where you cloned the repository, and run:
```
build.bat
```
If you want to run the built executable right after build, add the `--run` flag.

After building, if you want to package an installer, go to the installer/ directory and open the .iss file
in Inno Setup, and hit Ctrl+F9 (or go to the menu and click Build > Compile). The installer should be in your Output/
directory.

### Building on macOS
macOS tends to want to target the current version that the build is compiled on. Therefore, it is necessary to have much older SDKs in order to build for them.
The official macOS builds for this program are compiled with the macOS 11 Big Sur SDK, and is built with Qt 6.5.3 and the latest Rust toolchain. The Intel builds
target 10.15, but I am not exactly sure if they function correctly there (I have only tested down to Big Sur).

Requirements:
- A working C++ compiler and linker toolchain (preferrably Apple's Clang-based CommandLineTools)
- Qt 6.x installed with the official Qt installer (Homebrew builds are a hit-or-miss and often (always) have linking issues when deploying)
- Rust toolchain with Rust 2024 Edition support

After having installed the tools above, open a fresh Terminal and navigate to the directory where you cloned the repository.

First, add your Qt toolchain to your PATH and also set the QMAKE variable. For example, for a Qt installation at /opt/matthewyang/Qt,
```
export PATH=/opt/matthewyang/Qt/6.5.3/macos/bin:$PATH
export QMAKE=/opt/matthewyang/Qt/6.5.3/macos/bin/qmake
```
sets the necessary variables for the build.

Now, if you have another toolchain installed with Homebrew or something, make sure Apple's gets priority. Additionally, set the MACOSX_DEPLOYMENT_TARGET and SDKROOT.
For example, I would use this for the Apple Silicon build:
```
export PATH=/usr/bin:/usr/sbin:$PATH
export SDKROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX11.3.sdk
export MACOSX_DEPLOYMENT_TARGET=11.0
```

Now build:
```
./build-macos.sh
```
If you want to start the program immediately after running it, add the `--run` flag after the command before pressing enter.

The official distribution just compresses the application bundle under `target/bundle/` into a ZIP.
