# Table Of Contents
- [Table Of Contents](#table-of-contents)
- [Homebrew](#homebrew)
  - [Install](#install)
- [APT](#apt)
- [Manual Installation](#manual-installation)
  - [Downloading The Release](#downloading-the-release)
    - [Linux And WSL2](#linux-and-wsl2)
    - [MacOS](#macos)
    - [Windows](#windows)
  - [Installing The Release](#installing-the-release)
- [Running Porytiles](#running-porytiles)

# Homebrew
Porytiles is on [Homebrew!](https://brew.sh/)
Homebrew is now the recommended way to install Porytiles.
There are bottles for:
+ Linux amd64
+ Linux arm64
+ macOS amd64
+ macOS arm64

If you're a WSL or Linux user, you can use Homebrew. It's easy!
Check [the documentation here](https://docs.brew.sh/Homebrew-on-Linux) for more information.

## Install
Set up the Porytiles Homebrew tap via:
```
brew tap grunt-lucas/porytiles
```

Then you can install like:
```
brew install porytiles
```
This installs both the current `porytiles` binary and the `porytiles-legacy` binary, which is what this wiki documents.

To download updates,
you can use the standard Homebrew flow:
```
brew update && brew upgrade porytiles
```

# APT
Porytiles is not yet available as an `apt` PPA,
but I am planning to look into this in the future.

# Manual Installation
If you don't have `brew` or don't want to install it,
you can still install Porytiles manually.

## Downloading The Release
Your first step is to download the release for your desired platform.

### Linux And WSL2
Navigate to the [Releases section.](https://github.com/grunt-lucas/porytiles/releases)
Find the release you want to download.
Then simply download `porytiles-linux-X.zip`,
where `X` corresponds to the architecture of your system.
If you're not sure what your system architecture is,
it's probably `amd64`.
You can check the output of `uname -m` to determine your architecture.

> [!NOTE]
> The Linux release for Porytiles is statically linked, so you do not need to install any additional libraries. Everything should work out of the box!

### MacOS
Navigate to the [Releases section.](https://github.com/grunt-lucas/porytiles/releases) Find the release you want to download. Go ahead and download the `porytiles-macos-X.zip` for the `X` that corresponds to your MacOS architecture. If you are using a newer Mac laptop (i.e. Apple silicon, M1, M2, etc) that's `arm64`. If you happen to have an older Intel Mac, never fear, just grab the `amd64` release. You can run `uname -m` to check if you're unsure of your Mac's architecture.

> [!WARNING]
> While the MacOS Porytiles release statically links libpng and zlib, [MacOS does not support static linking for the standard library.](https://developer.apple.com/library/archive/qa/qa1118/_index.html) The MacOS Porytiles release is currently dynamically linked against your system's C++ standard library. You may run into problems if your system libraries are too old (a particular concern if you're using an Intel Mac). If you run into this problem, you have two options. Either 1) update your system libraries by downloading the latest MacOS developer tools or 2) build Porytiles from source with a new(ish) version of clang or gcc.

### Windows
Unfortunately, Porytiles does not support pure Windows at this time. If you are on a Windows machine, I recommend setting up WSL2 to run Porytiles. Once you have WSL2 set up, you can follow the [Linux and WSL2](#linux-and-wsl2) instructions above. Alternatively, you could try building from source. I have heard that MinGW can compile Porytiles with a little massaging. I don't have plans to support Porytiles compilation on pure Windows, but I am open to a PR contribution if anyone is able to get it working.

## Installing The Release
Next, unzip the download folder. And finally, place the `porytiles-legacy` executable somewhere on your system `$PATH`. If you're not sure what this means, just run the following command:
```
sudo cp ${DOWNLOADED_FOLDER}/porytiles-legacy /usr/local/bin
```
where `${DOWNLOADED_FOLDER}` is the name of whichever release directory you downloaded and unzipped. This will copy the `porytiles-legacy` executable to `/usr/local/bin`, which is the default Linux directory for user-installed exectuables! The same archive also contains the current `porytiles` binary, in case you want that one too.

> [!TIP]
> If you're seeing an error message saying `cp: porytiles-linux-amd64/porytiles-legacy: No such file or directory` or something similar, never fear. Your current working directory is not correct. If you don't know what this means, I highly recommend you pause and read through [this command line tutorial for Linux.](https://ubuntu.com/tutorials/command-line-for-beginners) If you're on MacOS, check out [this alternative tutorial.](https://macpaw.com/how-to/use-terminal-on-mac) Porytiles is a CLI application, so basic familiarity with CLI principles will be key to your success. Please invest the time!

# Running Porytiles
Now you can run:
```
porytiles-legacy --help
```
to confirm everything is working. Porytiles should print a lengthy help text to your terminal. If you see `bash: porytiles-legacy: command not found` or something similar, that means Porytiles is still not on your system `$PATH`. Please revisit the [Installing The Release](#installing-the-release) instructions above.
