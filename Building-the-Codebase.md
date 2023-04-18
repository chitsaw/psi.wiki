To build, first you will need to clone the Platform for Situated Intelligence [github repo](https://github.com/microsoft/psi "\psi"). Then, depending on which operating system you are, follow the steps below.

## On Windows

Visual Studio (2022 or 2019) is required to build the `Psi.sln` solution on Windows.

__Setup Visual Studio 2022__:

Install [Visual Studio 2022](https://www.visualstudio.com/vs/). The Community Edition of Visual Studio is sufficient. Make sure the following features are installed (you can check these features by running the Visual Studio Installer again and looking at both the Workloads and Individual components tabs):

* Workloads:
  * __.NET desktop development__
  * __Desktop development with C++__
  * __Universal Windows Platform development__

* Individual Components:
  * __.NET Core 3.1 Runtime (LTS)__
  * __MSVC v142 - VS 2019 C++ x64/x86 build tools (v14. 29-16.11)__
  * __MSVC v142 - VS 2019 C++ x64/x86 Spectre-mitigated libs (v14. 29-16.11)__
  * __C++ v14.29 (16.11) ATL for v142 build tools with Spectre Mitigations (x86 & x64)__
  * __Windows 10 SDK (10.0.18362.0)__

* Installation details (right-hand panel):
  * __Universal Windows Platform development__ (expand Optional tab):
    *  __C++ (v143) Universal Windows Platform tools__


__Setup Visual Studio 2019__:

Install [Visual Studio 2019](https://www.visualstudio.com/vs/). The Community Edition of Visual Studio is sufficient. Make sure the following features are installed (you can check these features by running the Visual Studio Installer again and looking at both the Workloads and Individual components tabs):

* Workloads:
  * __.NET desktop development__
  * __.NET Core cross-platform development__
  * __Desktop development with C++__
  * __Universal Windows Platform (UWP) development__
* Individual Components:
  * __MSVC v142 - VS 2019 C++ x64/x86 Spectre-mitigated libs (v14.xx, latest version)__
  * __MSVC v142 - VS 2019 C++ ARM64 build tools (v14.27)__
  * __C++ ATL for latest v142 build tools with Spectre Mitigations (x86 & x64)__
  * __C++ Universal Windows Platform support for v142 build tools (ARM64)__
  * __Windows 10 SDK (10.0.18362.0)__

__Optional prerequisites__:

A couple of the projects in the Platform for Situated Intelligence codebase have install prerequisites. If you want to build these projects as part of the solution, you will need to install the prerequisites below. If the prerequisites are not found, these projects will not be build (the rest of the solution will build correctly.)

* __RealSense Support__: the __Microsoft.Psi.RealSense.Windows.x64__ and __Microsoft.Psi.RealSense_Interop.Windows.x64__ projects (from the `Sources\RealSense` folder) provide support for the Intel RealSense depth camera. This requires the [Intel RealSense SDK v2.0](https://realsense.intel.com/sdk-2/) to be installed. Additionally, you will need to set an environment variable named `RealSenseSDKDir` that points to the location in which you installed the SDK (typically _C:\Program Files (x86)\Intel RealSense SDK 2.0_), and also ensure that the SDK bin folder (typically _C:\Program Files (x86)\Intel RealSense SDK 2.0\bin\x64_) is added to your system `Path` environment variable.

__Build__:

* Launch Visual Studio.
* Open the `Psi.sln` solution from the root of your cloned repo.
  * NOTE: The first time you open the solution, you may encounter a popup dialog prompting you to retarget certain projects to a later Windows SDK version and platform toolset. You may dismiss this dialog by clicking the Cancel button.
* From the *Build* menu choose *Rebuild Solution*.
  * This will build the currently selected configuration (Release or Debug).
  * It is a good idea to build both configurations - select the other configuration and rebuild.

## On Linux

Under Linux, we recommend using [Visual Studio Code](https://code.visualstudio.com/). A subset of projects are cross-platform and some offer Linux-specific implementations.

__Prerequisites__:

You will need .NET 5 on Linux. You can find the [installation instructions here](https://docs.microsoft.com/en-us/dotnet/core/linux-prerequisites). Be sure to install version 5.0, as some of the Psi packages require this in order to build. To check your installation, run `dotnet --info` in your terminal. You should see lists of information such as Runtime Environment and SDK Versions.

Although \psi is built on .NET Standard, IL assembly still depends on _Mono's_ `ilasm` tool. [Install at least `mono-devel`](https://www.mono-project.com/download/stable/#download-lin). It is important to install (or reinstall) Mono _after_ the .NET SDK. If you see an error such as `IL/MemoryAccess.il (16, 0): error : irrecoverable synatx error` it is likely due to an incompatible `ilasm` installation (try reinstalling Mono).

__Optional Prerequisites for FFmpeg Support__:

* The __Microsoft.Psi.Media.Linux__ and __Microsoft.Psi.Media_Interop.Linux__ projects (from the `Sources/Media` folder) provide limited support for playback of media files via [FFmpeg](https://ffmpeg.org/). Use of FFmpeg requires either the [FFMpeg development packages](https://packages.ubuntu.com/bionic/libavdevice-dev) to be installed, or the [FFmpeg source code](https://ffmpeg.org/download.html) to be downloaded and built. Currently only release 3.x of FFmpeg is supported. Additionally, you will need to set an environment variable named `FFMPEGDir` that points to the location of the FFmpeg libraries. More details on building with FFmpeg support may be found [here]((https://github.com/microsoft/psi/blob/master/Sources/Media/Microsoft.Psi.Media.Linux/Readme.md)).

__Build__:

To build, launch the `./build.sh` script. This will build all individual projects that support Linux by calling individual `build.sh` scripts that are associated with each of these projects.