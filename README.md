# WinStack

**Archived · Windows XP SP3 · February 2014**

Could the TCP/IP stack from [ReactOS 0.3.15](https://github.com/reactos/reactos/tree/ReactOS-0.3.15) run as a driver on Windows XP? I tried to find out by adapting the build and a few parts of the driver for the Windows Driver Kit.

## How far it got

The driver created TCP device objects and received I/O requests from higher layers. Both INF installation attempts failed. Unloading the driver sometimes caused a blue screen. The experiment stopped short of demonstrating a working replacement network stack.

**This is an unmaintained research archive. Do not install the driver on a working system.** The [original notes in Chinese](readme.txt) document the build environment and test results.

## Source and licensing

The ReactOS-derived driver and WinStack changes are distributed under the [GNU General Public License v2](COPYING). Individual files retain their original terms, including any later-version options. The bundled [lwIP code](lwip/COPYING) and other third-party components have their own notices.

See [Third-party notices](THIRD_PARTY_NOTICES.md) for source references, acknowledgements and the scope of the 2014 changes.
