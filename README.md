# Miniauio
This repo has the CMakeLists.txt for miniaudio single header library which I generally use for my personal projects 
to avoid the same boiler plate and so that I can directly vendor it as a git submodule.

Here is the original repo: [Link](https://github.com/mackron/miniaudio)
The license of the original work is [here](./MA-LICENSE.txt)

As for the custom CMakeLists.txt:
 - The library is a static library
 - It can be used for either C or C++ projects
 - The header file is `miniaudio.h`
 - In CMake, the name of the project is simply `miniaudio`