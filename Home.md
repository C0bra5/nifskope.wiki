1. Download the [Qt installer](https://www.qt.io/download-qt-installer)
2. If you don't have a Qt Account, make one (click the "Sign Up" link to make one).
3. log in to the installer.
4. Once you get to the installation type, select custom.
5. Make sure to select:
    * Qt -> Qt 5.15.2 -> MSVC 2019 64-Bit
    * Qt -> Developer and Designer Tools -> Qt Creator 8.0.2
    * Qt -> Developer and Designer Tools -> Qt Creator 8.0.2 CDB Debugger Support
    * Qt -> Developer and Designer Tools -> Debugging Tools for Windows
    * Qt -> Developer and Designer Tools -> Qt Design Studio 3.7.0
    * Qt -> Developer and Designer Tools -> CMake 3.24.2
    * Note: Some versions may differ; those were just the ones available when I installed everything.
6. Finish the installation process
7. Open the NifSkope.pro using Qt Creator.
8. Set it up for MSVC 2019 64-bit (just check the box and click create project)
9. click the hammer at the bottom left of the window and enjoy.

You can probably replace MSVC with MinGW 64-bit, but it doesn't compile when I do it so IDK. Have fun figuring out why!

