# CAPI hello world on the Maxim MAX78000FTHR and MAX32655FTHR

Not shipped as code. Generate the files from this page, then build and flash them with the steps
of the family's skill, as `SKILL.md` of this skill says. The app prints `Hello, World! (#n)` on the console once a second and needs no
Pmod, so it is the quickest check that the board, the toolchain and the flash work. The same
source builds for both boards.

## Folder

`$CAPI_WORKSPACE/hello-world-maxim/` (next to `capi`, `capi-maxim` and `no-OS-click`, not inside a repo):

```
CMakeLists.txt   module.yml   project.conf   .gitignore   src/main.c
```

Start `main.c`, `CMakeLists.txt`, `module.yml` and `project.conf` with `Copyright (c) 2026 Analog Devices, Inc.` and `SPDX-License-Identifier: BSD-3-Clause` (`/* */` in C, `#` in the others). `.gitignore` gets no header.

## CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.27)

if(NOT DEFINED CAPI_DIR)
    if(NOT DEFINED ENV{CAPI_DIR})
        message(FATAL_ERROR "CAPI_DIR not set. Export CAPI_DIR=/path/to/capi or pass -DCAPI_DIR=...")
    endif()
    set(CAPI_DIR "$ENV{CAPI_DIR}")
endif()
include("${CAPI_DIR}/sdk/cmake/capi_create_application.cmake")

capi_resolve_platform()              # before project(): CMake reads the toolchain file there
project(hello_world LANGUAGES C ASM) # a literal call, not inside a macro

# Needed by the MSDK on some boards (see the board READMEs, "Build and flash").
# Must come before capi_create_application.
add_compile_options(-Wno-error=implicit-function-declaration)

capi_create_application(hello_world SOURCES src/main.c)
```

## module.yml, project.conf, .gitignore

```yaml
name: hello_world
type: application
version: "0.1.0"
description: "Prints Hello, World! (#n) on the console once a second"
capi_version_requirement: ">=0.9.0"
depends:
  platform:
    maxim: {git: "https://github.com/analogdevicesinc/capi-maxim.git", checkout: main}
```

`project.conf` holds one line, `CONFIG_UART=y`. `.gitignore`: `build/`, `build-*/`, `capi.lock.yml`.

## src/main.c

```c
#include "capi_platform.h"
#include "capi_time.h"
#include "capi_uart.h"
#include "parameters.h"          /* bsp_uart_cfg comes from the board bsp */
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>

int main(void)
{
	struct capi_uart_handle *uart = NULL;
	uint32_t count = 0;

	capi_platform_init();
	capi_uart_init(&uart, &bsp_uart_cfg);
	capi_stdio_init(uart);               /* printf() reaches the console only after this */

	printf("\r\n*** hello world ***\r\n\r\n");

	while (1) {
		count++;
		printf("Hello, World! (#%" PRIu32 ")\r\n", count);
		capi_wait_ms(1000);
	}
}
```

## Build

`<board>` and `<target>` are in the board's README, "Build and flash" (the MAX32655FTHR is
`max32655fthr` with target `max32655`). Always `--fresh`.

```bash
: "${CAPI_WORKSPACE:?is not set}"; export CAPI_DIR=$CAPI_WORKSPACE/capi MAXIM_SDK_PATH=${MAXIM_SDK_PATH:-$CAPI_WORKSPACE/msdk}
cd $CAPI_WORKSPACE/hello-world-maxim
cmake --fresh -G Ninja -S . -B build-maxim/<board> -DPLATFORM=maxim -DBOARD=<board> -DTARGET=<target> -DUSE_VENDOR_TOOLCHAIN=OFF
cmake --build build-maxim/<board>
```

## What it must print

After a reset the console shows the banner, then one line a second, counting up from 1:

```
*** hello world ***

Hello, World! (#1)
Hello, World! (#2)
Hello, World! (#3)
```

A line the user sees counting up is the proof. `\r\n` in every `printf` (the console is a raw UART).

If the MAX78000FTHR console shows only `*` characters, that is a DAPLink fault: unplug the board's
USB cable and plug it back in. Do not change the baud rate or the code.
