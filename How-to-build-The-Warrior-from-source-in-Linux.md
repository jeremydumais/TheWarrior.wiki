## Install the requirements

The first step will be to ensure that the follow requirements are installed on your system :
- gcc
- cmake 3.10 +
- qt 5.15.0 with the qtopengl module
- conan
- libsdl2-dev
- libglm-dev
- freeglut3-dev
- libglew-dev
- libsdl2-ttf-dev

The following requirements will be installed via Conan during the build process :
- boost/1.73.0
- gtest/1.10.0
- fmt/7.1.3
- stb/20220909
- freetype/2.13.0

The next step is to clone the git repository :

```bash
git clone https://github.com/jeremydumais/TheWarrior.git
cd TheWarrior
mkdir build
cd build
conan install .. --output-folder=. --build=missing
```

## Build the application

### Debug mode
```bash
cmake .. -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake
cmake --build .
```
### Release mode
```bash
cmake .. -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build .
```

## Install the application

```bash
sudo cmake --install . --prefix /usr
```

## Launching the game

```bash
TheWarrior
```

## Launching the MapEditor

```bash
MapEditor
```

## Launching the ItemEditor

```bash
ItemEditor
```

## Run the unit tests

You can run every library tests manually like the example below : 
```bash
./bin/twModels_unittests
```

or you can run all the unit tests with the following script :
```bash
ctest --progress
```

![Unit tests example](https://raw.githubusercontent.com/jeremydumais/TheWarrior/medias/RunUnitTests.png)

## Build the application without the unit tests

```bash
cmake -DBUILD_TESTING=off ..
make
```