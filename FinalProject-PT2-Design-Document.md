# Design Document

### High-Level Architecture Diagram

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


### Tested Approaches and Issues Documented