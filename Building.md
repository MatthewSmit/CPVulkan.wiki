# Build Requirements
* [CMake](https://cmake.org/) 3.8+
* llvm 8
* Vulkan SDK 1.1.121.0+
* gsl
* glslang
* glm

## Using vcpkg
1. Install [CMake](https://cmake.org/)
1. Install [vcpkg](https://github.com/microsoft/vcpkg)
1. Install [Vulkan SDK](https://vulkan.lunarg.com/sdk/home). Ensure the environmental variable VULKAN_SDK points to this directory.
1. Install vcpkg packages
    1. If Windows x64:
       `vcpkg install llvm:x64-windows ms-gsl:x64-windows glm:x64-windows glslang:x64-windows vulkan:x64-windows`
    1. Otherwise: `./vcpkg install llvm ms-gsl glm glslang vulkan`
1. Create CPVulkan project.

        mkdir build
        cd build
        cmake .. -DCMAKE_TOOLCHAIN_FILE=$VCPKG_INSTALLATION_ROOT/scripts/buildsystems/vcpkg.cmake
1. Build
    1. If Visual Studio: Open CPVulkan.sln and build.
    2. If Make: `make -j4`
1. See [usage](https://github.com/MatthewSmit/CPVulkan/wiki/Usage)