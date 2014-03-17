# Using SLAPI with Ruby C Extension

This short guide describe the steps for adding SLAPI to the Ruby C Extension
examples in this repository.

Download the SketchUp C SDK and unpack it somewhere on your computer.
http://www.sketchup.com/intl/en/developer/sdk_start.html

## Step by Step

1. Open the Visual Studio solution.
1. Open the Properties for the SUEX_HelloWorld project.
1. Make sure to select all the configurations.
1. `Configuration Properties > C/C++ > Additional Include Directories`  
   Add the path to to SLAPI headers.
   ![](images/SLAPI-IncludePath.png)
1. `Configuration Properties > Linker > General`  
   Add the path to the binaries - remember to pick the 32bit x86 sub-folder since we use SLAPI within SketchUp's 32bit process.
   ![](images/SLAPI-LibraryPath.png)
1. `Configuration Properties > Linker > Input`  
   Add `slapi.lib` to Additional Dependencies.
   ![](images/SLAPI-AdditionalDependencies.png)
1. Save the changes and you are now good to go. Try it out with the SLAPI examples provided in the documentation to verify the setup is working.
   ![](images/SLAPI-WriteExample.png)
1. Build and Run
   ![](images/SLAPI-Test.png)