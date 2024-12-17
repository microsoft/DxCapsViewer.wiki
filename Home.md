https://go.microsoft.com/fwlink/?linkid=2136896

[![DxCapsViewer.exe](https://img.shields.io/github/downloads/microsoft/DxCapsViewer/latest/dxcapsviewer.exe?style=for-the-badge)](https://github.com/microsoft/DxCapsViewer/releases/latest/download/dxcapsviewer.exe) [![GitHub Release Date](https://img.shields.io/github/release-date/microsoft/DxCapsViewer?style=for-the-badge)](https://github.com/microsoft/DxCapsViewer/releases/latest) [![GitHub (Pre-)Release Date](https://img.shields.io/github/release-date-pre/microsoft/DxCapsViewer?color=a0a0a0&label=Prerelease&style=for-the-badge)](https://github.com/microsoft/DxCapsViewer/releases)

![GitHub last commit](https://img.shields.io/github/last-commit/microsoft/DxCapsViewer?style=for-the-badge) ![Azure DevOps build VS 2019](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2205?label=BUILD%20%28VS%202019%29&style=for-the-badge) ![Azure DevOps build VS 2022](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2206?label=BUILD%20%28VS%202022%29&style=for-the-badge)

![DirectX Logo](https://github.com/microsoft/DxCapsViewer/wiki/Dx_Logo.gif)  The **DirectX Caps Viewer** shows information about Direct3D 9, 10.0, 10.1, 11.x, and 12.

Developers should use this tool to verify the capabilities of their development and test computers, making sure that DirectX applications correctly test for current computer capabilities. It is suggested that applications be designed with fallback strategies if the required features are not available.

![DxCapsViewer](https://github.com/microsoft/DxCapsViewer/wiki/Screenshot.png)

See [this blog post](https://walbourn.github.io/directx-caps-viewer-update/)

# User's Guide

Select items in the tree view on the left. Information about the selected item appears in the pane on the right.

# Remarks

The DXGI section shows Direct3D 10, Direct3D 10.1, Direct3D 11, and DirectX 12 devices. As the majority of format support is required in the definition of these APIs, the tool only shows "optional" features that may or may not be present. The Direct3D 10 "Features" node, the ``D3D10_FEATURE_LEVEL_*`` nodes, and the ``D3D_FEATURE_LEVEL_`` nodes show a summary of the features available derived for the given hardware feature level. The remainder of the nodes show the results of ``CheckFormatSupport`` and ``CheckFeatureSupport`` calls for optional format usage and features.

> The tool no longer supports Direct3D 8 or prior, DirectInput, DirectSound, DirectPlay, or DirectMusic

# Building from source

This project is set up to use [CMake](https://cmake.org/) version 3.21 or later, and requires you have the latest Windows 10 SDK installed ([19041](https://walbourn.github.io/windows-10-may-2020-update-sdk/)) or later.

Using VS 2022 with **C++ CMake tools for Windows** component installed, you can open the ``CMakeLists.txt`` and build directly from the IDE. See [Microsoft Docs](https://docs.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio).

If you wish to use clang/LLVM instead of Visual C++ with VS 2022, you must also have the **Clang Compiler for Windows** component installed.

Using the command-line, you can generate a VS 2022 sln/vcxproj using:

```
cmake -G "Visual Studio 17 2022" -A x64 -B out -DCMAKE_SYSTEM_VERSION=10.0.19041.0
```

There are a number of CMake Presets available as well which you can use:

```
cmake --preset=x64-Debug
cmake --build out\build\x64-Debug
```

You can also make use of VCPKG for the latest DirectX 12 headers, the DirectX 12 Agility SDK, and/or the latest WARP.

> With VS 2022 17.6 or later, you can get VCPKG as a VS component via the `Microsoft.VisualStudio.Component.Vcpkg` component.

# Background

The ``DxCapsViewer.exe`` tool dates back to early versions of the DirectX SDK, and shipped up through the legacy DirectX SDK (June 2010) release. A version of this tool was then added to the Windows SDK for Windows 8, and it continues to ship in the Windows 10 SDK.

See [Microsoft Docs](https://docs.microsoft.com/en-us/windows/win32/directx-sdk--august-2009-)

# Credits

This tool dates back to the DirectX 5 era or even earlier, so a complete list of who contributed to this tool is lost to the mists of time. Thanks to Michael Anderson, Paul Bleisch, Andy Glaister, Amar Patel, Chuck Walbourn, Mikey Wetzel, and the numerous other Microsoft engineers who contributed to the DirectX SDK over the years.
