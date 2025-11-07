### WORK-IN-PROGRESS (i.e. really just a collection of sticky notes)

# Windows 
- I use [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for connecting to the UARTs on the hardware targets
  - Configuration
    - Enable local line editing
    - Enable local echo
    - Implicit CR in every LF
    - Implicit LF in every CR
  - The Kit.Core `env.bat` defines a DOSKEY macro `ports` that lists connected Serial Ports

## Host 
### MSVC, e.g. Visual Studio 2022 Community Edition
- Download the latest compiler from [here](https://visualstudio.microsoft.com/downloads/)
### Clang with MSVC backend
  - Download the latest compiler from [here](https://releases.llvm.org/)
    - Be sure to select the **msvc** backend/variant of the compiler
    - Requires the MVSC compiler to be installed.
  - Debugging is done using the Visual Studio IDE
    - There is a DOSKEY macro defined `vsdbg <executable-name>` that will launch the IDE for debugging
  - Do **not** add the toolchain to the command path
  - The default install directory for the env.bat scripts
    - The toolchain's `bin\` directory should be located here: `c:\compilers\clang-msvc-x86_64\`
   
## ARM Cortex M/R targets
### GCC arm-none-eabi
  - Download latest version of the compiler from [here](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads)
  - Debugging is done using Segger's Ozone stand-alone debugger (typically with a J-LINK)
    - Download Segger Ozone and J-Link tool suite [here](https://www.segger.com/downloads/jlink/)
  - Do **not** add the toolchain to the command path
  - The default install directory for the env.bat scripts
    - The toolchain's `bin\` directory should be located here: `c:\compilers\gcc-arm-none-eabi\`
      - Note: The Windows installer 'adds' a top level directory for the version being installed - this directory needs to be skipped/omitted.
 

# Linux/WSL
Note: I use Windows 11, WSL v2.x with Ubuntu 24.04
- I use minicom for a serial terminal for connecting to the UARTs on the hardware targets
  - install: `sudo apt install minicom`
    - Configuration:
      - local echo
      - Add LF
      - Add CR
      - For the ST NUCLEO eval boards with ST-LINK, the virtual UART is `/dev/ttyACM0`

## Host 
## Native GCC compiler
- If GCC and GDB are not already installed:
  - `sudo apt install build-essential`
  - `sudo apt install gdb`

## ARM Cortex M/R targets
### GCC arm-none-eabi
  - Install using: `sudo apt install gcc-arm-none-eabi`
  - Debugging is done using Segger's Ozone stand-alone debugger (typically with a J-LINK) natively in Linux/WSL
    - Download (Linux versions) Segger Ozone and J-Link tool suite [here](https://www.segger.com/downloads/jlink/)
      - install downloaded Debian packages:
        - `sudo apt install ./JLink_Linux_V884_x86_64.deb`
        - `sudo apt install ./Ozone_Linux_V340c_x86_64.deb`
    - WSL J-LINK USB Configuration:
      - Install the following: `sudo apt install usbutils`
      - Follow these [instructions](https://learn.microsoft.com/en-us/windows/wsl/connect-usb#attach-a-usb-device) for WSL access to the J-LINK USB device
        - Example sequence from the above link. `12-4` is the bus ID of my connected J-LINK device.  Using a ADMIN Power Shell
          ```
          usbipd list
          usbipd bind --busid 12-4
          usbipd attach --wsl --busid 12-4
          ```
          - Powering off the J-LINK or the following command with return access back to Windows
            - `usbipd detach --busid <busid>`  from the above example `12-4` is the `<busid>`
