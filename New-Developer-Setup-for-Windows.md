This is the Windows-specific guide as a companion to the common [New Developer Setup](https://github.com/shift72/shift72-template/wiki/New-Developer-Setup).

# Windows Subsystem for Linux (WSL) and Ubuntu

[Follow the docs to enable WSL 2 and install Ubuntu](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

Note: the Microsoft Store has a number of Ubuntu options, e.g. `18.04`, `20.04`. Choose the one without the version number as it will be the latest version.

* [About WSL](https://docs.microsoft.com/en-us/windows/wsl/about)
* [WSL 1 vs WSL 2](https://docs.microsoft.com/en-us/windows/wsl/compare-versions)
* [FAQ](https://docs.microsoft.com/en-us/windows/wsl/faq)

## Stay clear of Windows drives

Store your files in the Linux file system.

If your terminal path starts with `/mnt` it's mounted a Windows drive (e.g. `/mnt/c` is your `C:` drive in Windows) and you should immediately change to your Linux home directory with `cd ~`.
