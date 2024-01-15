## Table of Contents
- [Table of Contents](#table-of-contents)
- [MacOS](#macos)
- [Linux and WSL](#linux-and-wsl)
- [Windows](#windows)

## MacOS
Todo.

## Linux and WSL
Using a Linux/WSL release should be straightforward. Navigate to the [Releases section.](https://github.com/grunt-lucas/porytiles/releases) Find the release you want to download (I recommend whatever is latest). Then simply download `porytiles-linux-X.zip` where `X` corresponds to the architecture of your system. If you're not sure what your system architecture is, it's probably `amd64`. You can check the output of `uname -m` to determine your architecture. Note that the Linux release for Porytiles is statically linked, so you should not need to install any additional libraries. Everything should work out of the box!

## Windows
Unfortunately, Porytiles does not support pure Windows at this time. If you are on a Windows machine, I recommend setting up WSL to run Porytiles. Once you have WSL set up, you can follow the [Linux and WSL](#linux-and-wsl) instructions above.