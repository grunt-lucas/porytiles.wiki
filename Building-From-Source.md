## Table Of Contents
- [Table Of Contents](#table-of-contents)
- [Linux And WSL](#linux-and-wsl)
- [MacOS](#macos)
- [Windows](#windows)

## Linux And WSL
Run the following commands in sequence:
```
sudo apt-get update
sudo apt-get install zlib1g-dev
sudo apt-get install libpng-dev
sudo apt-get install cmake
sudo apt-get install g++
CXX=g++ cmake -B build -DCMAKE_BUILD_TYPE=Release
cd build
cmake --build .
cd ..
./build/Porytiles-0.x/tests/Porytiles0xTestSuite
# if those tests pass, you're all set, then just do
sudo cp build/Porytiles-0.x/cli/porytiles /usr/local/bin
```

## MacOS
Run the following commands in sequence:
```
brew install gcc
brew install libpng
brew install cmake
git clone git@github.com:grunt-lucas/porytiles.git
cd porytiles
CXX=g++-14 cmake -B build -DCMAKE_BUILD_TYPE=Release
cd build
cmake --build .
cd ..
./build/Porytiles-0.x/tests/Porytiles0xTestSuite
# if those tests pass, you're all set, then just do
sudo cp build/Porytiles-0.x/cli/porytiles /usr/local/bin
```

## Windows
Under construction. Try MinGW. Idk bro.