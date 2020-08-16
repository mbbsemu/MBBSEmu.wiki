On this Wiki Article we'll dive into the topic of debugging a MajorBBS/Worldgroup module, showing how MBBSEmu is setup to assist with debugging not just at an API level but within the emulated x86 Core.

# Tools

* Disassembler (any one of the following)
    * `IDA Home` ([Link](https://www.hex-rays.com/products/idahome/)) - The most affordable version of IDA that handles MajorBBS/Worldgroup Modules very well, is the best tool for the job
    * `MBBSDASM` ([Link](https://github.com/enusbaum/MBBSDASM)) - A disassembler I wrote for MajorBBS/Worldgroup modules. Not interactive like IDA, but outputs a human readable disassembly.
* Development Tools (any one of the following)
    * `Visual Studio 2019 Professional` ([Link](https://visualstudio.microsoft.com/vs/professional/)) **RECOMMENDED** - Best IDE for debugging and running C# and .Net Core on Windows
    * `Visual Studio Mac` ([Link](https://visualstudio.microsoft.com/vs/mac/)) - Capable IDE from Microsoft for C# and .Net Core development on OSX
    * `JetBrains Rider` ([Link](https://www.jetbrains.com/rider/)) - Cross platform IDE for C# and .Net Core Development, best Cross-Platform solution
* Miscellaneous Tools
    * `HxD` ([Link](https://mh-nexus.de/en/hxd/)) - Hex Editor for Windows, very helpful in opening and looking through different files including Btrieve, ANSI, custom module files, etc.
    * `Wireshark` ([Link](https://www.wireshark.org/)) - Helpful for intercepting and analyzing data sent between MBBSEmu and a Telnet/Rlogin client

# Exercise

For tutorial we're going to be taking a look at the Character Interceptor Routine registered by `GSBL->btuchi()` by Tournament LORD for MajorBBS (`RTSLORD`). We'll demonstrate how to set breakpoints within MBBSEmu to capture where different events are being fired as well as how to analyze the x86 Assembly as it goes through the MBBSEmu x86 Emulator.

# Starting

The majority of Debug messaging within MBBSEmu is wrapped in a `#if DEBUG` preprocessor directive. This is done to maximize the performance of MBBSEmu when compiled in `Release` configuration. In order to be able to debug MBBSEmu, you must run it in `Debug` configuration to see all available debug messages.

After starting `RTSLORD` in MBBSEmu and entering the module as a user, we see the following line in the debug log:

`2020-08-16 11:46:14.3331 Info MBBSEmu.HostProcess.ExportedModules.Galgsbl.btuchi Assigned Character Interceptor Routine 0002:1409 to Channel 0`

![](images/debug_btuchi.png)