## Table Of Contents
- [Table Of Contents](#table-of-contents)
- [Linux And WSL](#linux-and-wsl)
- [MacOS](#macos)
- [Windows](#windows)

## Linux And WSL
Todo.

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
./build/Porytiles-1.x/tests/Porytiles1xTestSuite
# if those tests pass, you're all set, then just do
sudo cp build/Porytiles-1.x/cli/porytiles /usr/local/bin
```

## Windows
Under construction. Try MinGW. Idk bro.