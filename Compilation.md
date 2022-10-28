1. Fork the repo.
2. Download the [Qt installer](https://www.qt.io/download-qt-installer)
3. If you don't have a Qt Account, make one (click the "Sign Up" link to make one).
4. log in to the installer.
5. Once you get to the installation type, select custom.
6. Make sure to select:
    * Qt -> Qt 5.15.2 -> MSVC 2019 64-Bit
    * Qt -> Developer and Designer Tools -> Qt Creator 8.0.2
    * Qt -> Developer and Designer Tools -> Qt Creator 8.0.2 CDB Debugger Support
    * Qt -> Developer and Designer Tools -> Debugging Tools for Windows
    * Qt -> Developer and Designer Tools -> Qt Design Studio 3.7.0
    * Qt -> Developer and Designer Tools -> CMake 3.24.2
    * Note: Some versions may differ; those were just the ones available when I installed everything.
7. Finish the installation process
8. Open the NifSkope.pro using Qt Creator.
9. Set it up for MSVC 2019 64-bit (just check the box and click create project)
10. Click the hammer at the bottom left of the window and enjoy.

You can probably replace MSVC with MinGW 64-bit, but it doesn't compile when I do it so IDK. Have fun figuring out why!

