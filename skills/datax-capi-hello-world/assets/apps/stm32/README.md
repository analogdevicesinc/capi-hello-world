# CAPI hello world on STM32 NUCLEO boards

Not shipped as code. Generate the files from this page, then build and flash them with the steps
of the family's skill, as `SKILL.md` of this skill says. The app prints `Hello, World! (#n)` on the console once a second and needs no
CN0414, so it is the quickest check that the board, the toolchain, OpenOCD and the flash work. The same source builds for
the NUCLEO-F756ZG, F767ZI, H563ZI and H753ZI.

## Folder

`$CAPI_WORKSPACE/hello-world-stm32/` (next to `capi` and `capi-stm32`, not inside a repo):

```
CMakeLists.txt   CMakePresets.json   module.yml   project.conf   .gitignore   src/main.c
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
    stm32: {git: "https://github.com/analogdevicesinc/capi-stm32.git", checkout: main}
```

`project.conf` holds one line, `CONFIG_UART=y`. `.gitignore`: `build/`, `build-*/`, `capi.lock.yml`.

## CMakePresets.json

Version 7, `cmakeMinimumRequired` 3.27, generator `Ninja`. One configure preset per board, named
`<board>` (`nucleo-f756zg`, `nucleo-f767zi`, `nucleo-h563zi`, `nucleo-h753zi`), with `binaryDir`
`${sourceDir}/build-stm32/<board>` and in `cacheVariables` `PLATFORM=stm32`, `BOARD=<board>` and
`TARGET` from the board's README (`$CAPI_WORKSPACE/capi-stm32/boards/<board>/README.md`; for example
`stm32h753` for the NUCLEO-H753ZI). Any other `cacheVariables` the board README asks for go in the
same place.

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

## Build and flash

Use the `EXPORT` lines `SKILL_DIR/../datax-capi-stm32/scripts/check-stm32-setup.sh <board>` prints (`PATH`, `CAPI_WORKSPACE`,
`CAPI_DIR`, `OPENOCD_PATH`) in every command.

```bash
cd $CAPI_WORKSPACE/hello-world-stm32
cmake --preset <board> -DOPENOCD_PATH=<openocd>
cmake --build build-stm32/<board>
cmake --build build-stm32/<board> --target flash      # overwrites the program on the board
```

A good flash ends with `Verified OK`; wait two seconds before reading the console.

## What it must print

After a reset the console shows the banner, then one line a second, counting up from 1:

```
*** hello world ***

Hello, World! (#1)
Hello, World! (#2)
Hello, World! (#3)
```

A line the user sees counting up is the proof. `\r\n` in every `printf` (the console is a raw UART).
