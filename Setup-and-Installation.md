# Setup and Installation
This document describes the setup and installation process for the CustomL library, using the Makefile framework.

**Project Structure:**

The project will have the following structure:

```
CustomLogging/
├── include/
│   └── Log.hpp
├── src/
│   ├── **.hpp
│   ├── **.cpp
├── example/
│   ├── example.cpp
│   └── benchmark.cpp
└── Makefile
└── License.md
└── README.md
```
**Requirement:**

C++ Compiler: A C++ compiler that supports **C++26** (adjust CXX_FLAG accordingly) is required (e.g., `g++`).

Make: The make utility is needed to automate the build process (e.g, `make`, `mingw32-make`).

**Setup and Build:**

Clone/Copy/Download the entire CustomL directory to your desired location.

Build the Library and Examples: Open a terminal in the CustomL directory and run the following command:

``` bash
make build
```
This command will:

* Create the build, `build/object`, and `build/library` directories.
* Compile the source files (`Formatter.cpp`, `Logger.cpp`, `example.cpp`, `benchmark.cpp`) into object files (`.o`).
* Create the **shared library** `libCustomL.so` (Linux) or `CustomL.dll` (Windows) in the build/library directory.
* Link the object files and the library to create the executable examples (`build/Example` and `build/Benchmark`).

(Optional) Rebuild: If you make changes to the source code, you can rebuild the project using:

``` bash
make rebuild
```
This command will clean the build directory and perform a fresh build.  You can also use make recompile to only compile the source files.

**Running the Examples:**

Currently, this build contains 2 separate example:
* Example - Show the basic process of the logging system
* Benchmark - Perform and show some stats on your system

To run the program:
``` bash
./build/* # Linux/macOS
build/*.exe # Windows
# Replace the "*" with the name of the example program
```
or directly use the executable file in the
**Using the Library in Your Project:**

Include Header: In your project's source files, include the `Log.hpp` header file:
``` c++
#include "Log.hpp" // Or the appropriate path if not in the include directory
```
When compiling your project, you'll need to link against the CustomL library. Here's how you might do it with `g++`:
``` bash
g++ -std=c++26 -Wall -Wextra -pedantic -I<path_to_include_dir> -L<path_to_library_dir> -lCustomL -o your_program
# Replace <path_to_include_dir> with the actual path to the include directory (e.g., include).
# Replace <path_to_library_dir> with the path to the directory containing the library (e.g., build/library).
```
> On Linux, you may also need to set the runtime library path using -Wl,-rpath=<path_to_library_dir> or by setting the LD_LIBRARY_PATH environment variable. This ensures the system can find the shared library at runtime. The Makefile already includes this.

Use the Logging Functions: You can now use the logging functions defined in Log.hpp in your code.  Make sure you have correctly defined the log levels and instantiated the LogLevels class as described in the previous explanation of the logging library's usage.

**Cleaning Up:**

To remove the build files, run:

``` bash
make clean
```
This will delete the build directory.

**Cross-Platform Considerations:**

The Makefile includes conditional logic for Windows and Linux/Unix systems to handle different executable and library extensions.  This makes the build process relatively portable.  However, you may need to adjust the Makefile further if you are targeting other operating systems. The use of -fPIC is crucial for creating shared libraries on Linux/Unix systems. The -Wl,-rpath flag is essential for ensuring that the executable can find the shared library at runtime.  This is a better approach than relying on environment variables.