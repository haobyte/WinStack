# Source and third-party notices

## ReactOS and WinStack

The baseline is [ReactOS 0.3.15](https://github.com/reactos/reactos/tree/ReactOS-0.3.15), revision `f252c92640621cab0e9fbfc459405f3b25334f24`. The archive includes material from the [TCP/IP driver](https://github.com/reactos/reactos/tree/ReactOS-0.3.15/drivers/network/tcpip), the [IP library](https://github.com/reactos/reactos/tree/ReactOS-0.3.15/lib/drivers/ip), the [worker library](https://github.com/reactos/reactos/tree/ReactOS-0.3.15/lib/drivers/chew), and ReactOS headers.

The ReactOS-derived driver and WinStack's changes to the driver are distributed under the [GNU GPL v2](COPYING). Original copyright notices, exceptions and permissions remain in force. In particular, portions of `include/linux.h`, `include/tcpcore.h` and `include/tcpdef.h` permit GPL v2 or later. The headers in [include/pseh](include/pseh) carry individual notices, including the MIT terms for KJK::Hyperion's work and the GPL notice in `pseh3.h`.

Hao recorded the Windows XP port on 2014-02-27. It reorganized sources for the WDK build, added build files and adjusted includes, declarations and driver code. The date on the file notices is the date those changes entered this archive. The archive update on 2026-12-29 added documentation, license texts and source comments. It did not change executable code or rebuild the original objects.

## lwIP

The [lwIP sources distributed with ReactOS 0.3.15](https://github.com/reactos/reactos/tree/ReactOS-0.3.15/lib/drivers/lwip) retain their [upstream license](lwip/COPYING) and the notices in each file. The API object files in `lwip/src/api/objchk_wxp_x86/i386/` accompany the [API sources](lwip/src/api). The following notice applies to the corresponding lwIP API code and objects where indicated in the source headers.

```text
Copyright (c) 2001-2004 Swedish Institute of Computer Science.
All rights reserved.

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.
3. The name of the author may not be used to endorse or promote products
   derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE AUTHOR ``AS IS'' AND ANY EXPRESS OR IMPLIED
WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT
SHALL THE AUTHOR BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT
OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING
IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY
OF SUCH DAMAGE.
```

## PPP acknowledgements

The [PPP sources](lwip/src/netif/ppp) include software developed by the Australian National University, Carnegie Mellon University, Gregory M. Christy, Eric Rosenquist, and the University of California, Berkeley. Their respective copyright notices, redistribution terms and disclaimers are preserved in the files.

This product includes software developed by the NetBSD Foundation, Inc. and its contributors. Martin Husemann contributed the original PPPoE code.

The PPP code in `md5.c` and `md5.h` is derived from the RSA Data Security, Inc. MD5 Message-Digest Algorithm.

The original notices and conditions in these files apply to their respective portions. No endorsement by the authors or their institutions is implied.
