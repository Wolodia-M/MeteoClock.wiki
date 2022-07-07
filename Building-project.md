### Apps

***

To compile and upload this project you need:
* [VS Code](https://code.visualstudio.com/)
* [PlatformIO](https://platformio.org/install/ide?install=vscode) for VS Code
* You can use any ide that support PlatfotmIO, but this tutorial cover only VSCode version.
* External programmer if used mcu
without bootloader or arduino pro mini
* If using external programmer you also need [AVRDUDE](https://github.com/avrdudes/avrdude/)

***

### Steps to compile
1. Connect modules to arduino.
2. Setup VS Code and Platform IO.
3. Import this project to Platform IO.
4. Make sure that you have internet connection to download libraries.
5. Connect board via USB.
6. Check the board COM and write that to platformio.ini as "upload_port = COMx" or "/dev/ttyUSBx" or "/dev/ttyACMx" where x - port number.
7. Press upload button is VS Code.
8. Project uploaded!

***
