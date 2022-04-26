# Design Document

### High-Level Architecture Diagram

![image](https://user-images.githubusercontent.com/41262678/163774154-7fb01924-7ce0-4dfc-a3e3-6aae6c116c8e.png)


### High-Level Steps 

* Provision an Ubuntu Virtual Machine on AWS to test the building and debugging of the code.
* Install Ubuntu Desktop on the server for GUI
* Clone the required repository (https://github.com/alekhyachalla/SoftwareArchitectureCLassApplication)
* Install the CMake converter on Ubuntu
* Utilize a CMake converter to convert the .sln files to CMakelists.txt files in all the directories. ( We used an opensource Cmake convertor to achieve the functionality)
* Download and install an IDE like Clion along with other dependencies like .NET and build-essentials
* Build and run the CMake project on Clion 

### Requirements

* Linux Server ( Ubuntu in this use-case )
* Install dependencies on Ubuntu like git, GCC, .NET SDK, build-essentials, Cmake-Converter
* GitHub repository containing the C++ code 


### Tested Approaches and Issues Faced

1. Tried to run the C++ code in the Jetbrains Rider IDE on the Jetbrains docker container. But, Faced MSBuild issues(screenshot below).
   So, we tried to utilize the Unreal Engine development for Rider which provides Cross-platform compatibility but ended up facing the same issue with the native build engine as well. 

![image](https://user-images.githubusercontent.com/41262678/163773278-e6b9bad2-2ef4-4354-8dd7-e250c4149774.png)


So finally, the approach shifted towards CMake as mentioned in the High-Level Steps.


# GoogleTest

Please refer to the directories SAtests and BindingTests. Mainly we plan to test CoreUnitTest.
(Please note that they only check some values in the existing functionality to make sure the same functionality is maintained in the Linux environment.)


