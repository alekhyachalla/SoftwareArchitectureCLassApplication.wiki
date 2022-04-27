# Implementation

We have implemented the project according to the design documented in FinalProjectPT2. We have used Github and the source course repository and the source code needs to be cloned in the Remote Linux VM to build. We have predominantly focused on building the Google Tests and building Core and a few others.  We have performed and achieved the following. The issues faced during this process are also documented as follows:

* Created an Ubuntu Virtual Machine on AWS     (Required Requirement)
* Installed the dependencies like packages and tools such as CMake, gtest, CLion, .NET SDK etc
* We have utilized the CMake converter to convert the .sln files to CMakeLists.txt and also individual CMakeLists.txt files for each subdirectory. The CMake files have also been modified by us to enable a better build process and navigate issues when faced.   (Desired Requirements)
* Successfully Built UnitTest on both Linux and Windows Environments    ( Required Requirement )

The following are some screenshots of the Unit Tests process:

1. Installation of packages like gtest

![image](https://user-images.githubusercontent.com/41262678/165401211-7d75f80e-33be-431e-b144-fb4737a32603.png)

2. The following is the successful build of the CoreUnitTest:
![image](https://user-images.githubusercontent.com/41262678/165401399-4c098fd7-f385-4e93-bdc7-cd8f94450fb4.png)


# Conclusions and Future Work

The Following requirements worked out:

* We were able to convert the .sln file to CMakeLists.txt and also individual CMakeLists.txt files for each subdirectory
* Successfully Installed Gtest on Ubuntu and were able to run Unit tests on Ubuntu Remote VM. We utilized CoreUnitTest for testing.
* Made changes to the Core and a few others like code changes and uninstalled Boost. 

In conclusion, we faced issues with building the said Core. The following are the workarounds and solutions we tried:
* Changed the Exports files and also found workarounds for windows specific dependencies
* Tried to also run only Core or other ones separately but ended up facing multiple errors related to Windows-specific code parts. ( like windows specific APIs, windows.h and header issues )
* Also tried running the project with Cmake remote deploy on Linux VM on Visual Studio. This caused the same errors as well.

So for Future work, we want to focus on successfully exporting the precompiled headers and also finding a workaround for the issues mentioned. 
And We also give permission to use the GitHub repository



