# Table Of Contents
- [Table Of Contents](#table-of-contents)
- [Downloading The Release](#downloading-the-release)
  - [Linux And WSL2](#linux-and-wsl2)
  - [MacOS](#macos)
  - [Windows](#windows)
- [Installing The Release](#installing-the-release)
- [Running Porytiles](#running-porytiles)

# Downloading The Release
Your first step is to download the release for your desired platform.

## Linux And WSL2
Using a Linux/WSL2 release should be straightforward. Navigate to the [Releases section.](https://github.com/grunt-lucas/porytiles/releases) Find the release you want to download. ~If you care about stability, you can scroll back to the latest versioned release.~ There are currently no stable, versioned releases. I am working on addressing this. For now, I'd recommend grabbing the latest nightly release.

Then simply download `porytiles-linux-X.zip` where `X` corresponds to the architecture of your system. If you're not sure what your system architecture is, it's probably `amd64`. You can check the output of `uname -m` to determine your architecture. ~Note that the Linux release for Porytiles is statically linked, so you do not need to install any additional libraries. Everything should work out of the box!~ Not currently true, working on a fix for this.

## MacOS
Using a MacOS release is a tad more complicated, since Apple discourages static linking for MacOS executables. Before downloading Porytiles from the [Releases section](https://github.com/grunt-lucas/porytiles/releases), you'll need to install a few libraries. Assuming you already have [Homebrew installed](https://brew.sh/), install `libpng` by running:
```
brew install libpng
```
If you have been decomp hacking on Mac, you probably already had this installed. Next, you'll need the LLVM C++ libraries. You can get these by installing the latest LLVM via:
```
brew install llvm
```
Boom! Once that's done, navigate to the [Releases section.](https://github.com/grunt-lucas/porytiles/releases) Find the release you want to download. ~If you care about stability, you can scroll back to the latest versioned release.~ There are currently no stable, versioned releases. I am working on addressing this. For now, I'd recommend grabbing the latest nightly release.

Go ahead and download the `porytiles-macos-X.zip` for the `X` that corresponds to your MacOS architecture. If you are using a newer Mac laptop (i.e. Apple silicon, M1, M2, etc) that's `arm64`. If you happen to have an older Intel Mac, never fear, just grab the `amd64` release. You can run `uname -m` to check if you're unsure of your Mac's architecture.

## Windows
Unfortunately, Porytiles does not support pure Windows at this time. If you are on a Windows machine, I recommend setting up WSL2 to run Porytiles. Once you have WSL2 set up, you can follow the [Linux and WSL2](#linux-and-wsl2) instructions above. Alternatively, you could try building from source. I have heard that MinGW can compile Porytiles with a little massaging. I don't have plans to support Porytiles 0.x compilation on pure Windows, since Porytiles 1.x in Go should work on Windows out of the box.

# Installing The Release
Next, unzip the download folder. And finally, place the Porytiles executable somewhere on your system `$PATH`. If you're not sure what this means, just run the following command:
```
sudo cp ${DOWNLOADED_FOLDER}/porytiles /usr/local/bin
```
where `${DOWNLOADED_FOLDER}` is the name of whichever release directory you downloaded and unzipped. This will copy the `porytiles` executable to `/usr/local/bin`, which is the default Linux directory for user-installed exectuables!

> [!TIP]
> If you're seeing an error message saying `cp: porytiles-linux-amd64/porytiles: No such file or directory` or something similar, never fear. Your current working directory is not correct. If you don't know what this means, I highly recommend you pause and read through [this command line tutorial for Linux.](https://ubuntu.com/tutorials/command-line-for-beginners) If you're on MacOS, check out [this alternative tutorial.](https://macpaw.com/how-to/use-terminal-on-mac) Porytiles is a CLI application, so basic familiarity with CLI principles will be key to your success. Please invest the time!

# Running Porytiles
Now you can run:
```
porytiles --help
```
to confirm everything is working. Porytiles should print a lengthy help text to your terminal. If you see `bash: porytiles: command not found` or something similar, that means Porytiles is still not on your system `$PATH`. Please revisit the [Installing The Release](#installing-the-release) instructions above.
