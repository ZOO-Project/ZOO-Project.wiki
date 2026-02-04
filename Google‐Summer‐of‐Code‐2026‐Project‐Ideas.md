# ZOO-Community _@_ GSoC _with_ OSGeo

We are floating the project ideas for [ZOO-Project](https://github.com/ZOO-Project/ZOO-Project) on this wiki. The project ideas are explained in detail below:

_Idea(s):_

## **ZOO-Project**

1. ### Replace autotools with CMake 

Duration - 12 Weeks

The ZOO-Project has been using autotools for years, and it would benefit to support the CMake build system to handle multiple build platforms (cf. https://github.com/ZOO-Project/ZOO-Project/issues/105). Initially, the ZOO-Project ran on Windows, but as we moved to the cloud, the developer had no interest in maintaining Windows support. In consequence, the code was changed and cannot be built on Windows anymore. In addition, the Makefile.vc used to build the Windows version was not maintained over the years. 

**Mentor**: [[Gérald Fenoy](https://www.osgeo.org/member/gerald-fenoy/), [Rajat Shinde](https://www.osgeo.org/member/shinde/), 

**Difficulty**: Hard

**Pre-requisites**: C, C++, CMake

**Expected Outcome**: ZOO-Project built with CMake

**Idea in Detail**: We are expecting the following deliverables from the project:

-   The selected contributor is expected to provide a CMakefile for the ZOO-Kernel.

-   The contributor is expected to:

    -    Provide a CMakefile for the ZOO-Kernel.

    -    provide a CMakefile for the C/C++ ZOO-Services

    -    Provide documentation on how to build ZOO-Kernel and ZOO-Services.

The Contributors are encouraged to reach out to[Gérald Fenoy](https://www.osgeo.org/member/gerald-fenoy/) and[  Rajat Shinde](https://www.osgeo.org/member/shinde/) for any queries regarding the test mentioned above. The queries can also be posted to OSGeo SOC mailing list - soc(AT)lists(DOT)osgeo(DOT)org or the [ZOO Project Slack channel](http://zoo-project.slack.com).

_**Apart from this, the best idea is YOUR IDEA. Please feel free to propose your idea and talk about it with us.**_