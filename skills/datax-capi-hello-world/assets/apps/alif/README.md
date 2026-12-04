# CAPI hello world on the Alif DK-B1 and DK-E8

Not shipped as code. Generate the files from this page, then build and flash them with the steps
of the family's skill, as `SKILL.md` of this skill says. The app prints `Hello, World! (#n)` on the console once a second and needs no
Click board, so it is the quickest check that the board, the toolchain and the flash work.

## Folder

`$CAPI_WORKSPACE/hello-world-alif/` (next to `capi` and `capi-alif`, not inside a repo):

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

# Workaround: the Alif DFP in the workspace (c355e21) is newer than capi-alif's board
# RTE_Device.h (c2f3f20) and reads I3C hot-join settings that file does not define.
# Alif's default is disabled. Must come before capi_create_application.
add_compile_definitions(RTE_I3C_SLAVE_HOT_JOIN_ENABLE=0 RTE_LPI3C_SLAVE_HOT_JOIN_ENABLE=0)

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
    alif: {git: "https://github.com/analogdevicesinc/capi-alif.git", checkout: main}
```

`project.conf` holds one line, `CONFIG_UART=y`. `.gitignore`: `build/`, `build-*/`, `capi.lock.yml`.

## CMakePresets.json

Version 7, `cmakeMinimumRequired` 3.27, generator `Ninja`. One configure preset for every row of
the "Presets" table in the DK-B1 and DK-E8 board READMEs (name, `binaryDir`, `PLATFORM`, `BOARD`,
`TARGET` as plain strings in `cacheVariables`). The workspace uses these three; the flash step
looks for the `binaryDir` values:

| Preset | `binaryDir` | `PLATFORM` | `BOARD` | `TARGET` |
|---|---|---|---|---|
| `dk-b1-rtss-he` | `${sourceDir}/build-alif/dk-b1` | `alif` | `dk-b1/rtss_he` | `dk-b1_rtss_he` |
| `dk-e8-rtss-he` | `${sourceDir}/build-alif/rtss_he` | `alif` | `dk-e8/rtss_he` | `dk-e8_rtss_he` |
| `dk-e8-rtss-hp` | `${sourceDir}/build-alif/rtss_hp` | `alif` | `dk-e8/rtss_hp` | `dk-e8_rtss_hp` |

Build only the preset the board README says for the user's board.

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

```bash
: "${CAPI_WORKSPACE:?is not set}"; export CAPI_DIR=$CAPI_WORKSPACE/capi
export ALIF_SETOOLS_PATH=$CAPI_WORKSPACE/setools/app-release-exec-linux
export ALIF_CMSIS_DFP_PATH=$CAPI_WORKSPACE/alif_ensemble-cmsis-dfp CMSIS_6_PATH=$CAPI_WORKSPACE/CMSIS_6
cd $CAPI_WORKSPACE/hello-world-alif
cmake --preset <preset>
cmake --build <binaryDir from the table>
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
