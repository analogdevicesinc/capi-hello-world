---
name: datax-capi-hello-world
description: Build, flash and run the CAPI hello world on an Alif DK-B1 or DK-E8, a Maxim MAX78000FTHR or MAX32655FTHR, or an STM32 NUCLEO-F756ZG, F767ZI, H563ZI or H753ZI, and show its console printing "Hello, World! (#n)" once a second. A quick check that the board, the cable, the toolchain and the flash work, with no Click, Pmod or sensor. Use it when the user asks to run hello world, check the setup or prove a board with CAPI.
license: Apache-2.0
compatibility: Linux host (arm64 or x86-64) with a CAPI workspace ($CAPI_WORKSPACE) holding capi and the platform package of the board (capi-alif, capi-maxim or capi-stm32), plus the toolchain and flash tools of that family (Arm GNU toolchain, cmake, ninja; Alif SETOOLS through box64, or OpenOCD, or STM32CubeMX with the ST OpenOCD). Needs the datax-no-os skill and the skill of the board's family (datax-capi-alif, datax-capi-maxim or datax-capi-stm32) installed next to it. Needs no network access. The board is plugged into the host, and the user is at the board to set switches and press buttons.
metadata:
  displayName: "CAPI hello world on Alif, Maxim and STM32 boards (ADI DataX™)"
  program: datax
  version: "0.1.0"
  home: "capi-hello-world/skills/datax-capi-hello-world"
  owner: "@stolniceanuiustin"
  maintainers: "@stolniceanuiustin @Nicolae-daniel-Deaconescu_adi"
---

# CAPI hello world on every supported board

Goal: a small CAPI app that prints `Hello, World! (#n)` on the board's console once a second is
written, built, flashed to the user's board, and seen counting up. It needs no Click, Pmod or
sensor, so it proves the board, the cable, the toolchain and the flash on their own.

The board plugs straight into this computer (the host) over USB. The workspace is
`$CAPI_WORKSPACE`. The app is not shipped as code: write it from the page for the board's family,
below. The facts about a board (switches, USB port, presets, flash command, console speed) are in
that board's README in the workspace, and the steps to set up, build, flash and read the console
are in the family's skill, so this skill does not repeat either.

`SKILL_DIR` is this skill's folder (normally `~/.claude/skills/datax-capi-hello-world`). The
`datax-no-os` skill sits next to it: the output contract and the `serial-log` console viewer
are defined in it (`SKILL_DIR/../datax-no-os/SKILL.md`).

Assume the user is not an experienced embedded developer: before each step say in one plain
sentence what it does, name the exact cable, switch or button, show the commands you run, and
report outcomes rather than raw output.

## Where the facts are

| Family | Board | Board README | App page | Family skill |
|---|---|---|---|---|
| Alif | DK-B1, DK-E8 | `$CAPI_WORKSPACE/capi-alif/boards/<board>/README.md` | `SKILL_DIR/assets/apps/alif/README.md` | `datax-capi-alif` |
| Maxim | MAX78000FTHR, MAX32655FTHR | `$CAPI_WORKSPACE/capi-maxim/boards/<board>/README.md` | `SKILL_DIR/assets/apps/maxim/README.md` | `datax-capi-maxim` |
| STM32 | NUCLEO-F756ZG, F767ZI, H563ZI, H753ZI | `$CAPI_WORKSPACE/capi-stm32/boards/<board>/README.md` | `SKILL_DIR/assets/apps/stm32/README.md` | `datax-capi-stm32` |

`<board>` is the board name in lower case without a dash for Maxim (`max78000fthr`,
`max32655fthr`), `dk-b1` and `dk-e8` for Alif, and `nucleo-f756zg`, `nucleo-f767zi`,
`nucleo-h563zi`, `nucleo-h753zi` for STM32. If the board README is missing, the workspace is older
than this skill: tell the user the setup is incomplete and stop. Do not download or clone anything.

## Output contract

The first line of the final answer is one of:

```
ADI DATAX CAPI: READY - <family> <board> hello world, Hello, World! (#<n>)
ADI DATAX CAPI: INCOMPLETE - <first step that failed or was skipped>
```

READY only when the app was built and flashed in this run and the console showed the counter
going up: at least two lines with different numbers, read from `~/serial.log` after the flash.

## 1. Ask the board

Ask two multiple-choice questions, **every run**, even when the user already named a board. Use
your harness's multiple-choice question feature with exactly these options and do not ask in free
text. If the harness has no such feature, show each list numbered and ask for the number. Ask
them **one at a time**, each in its own call with a single question: a call with several
questions ends with a review-and-submit step, and nobody should have to confirm. When the last
answer arrives, start working at once: no recap, no "shall I start?", no confirmation. If the
`datax-no-os` skill already asked the family in this run, do not ask it again.

1. **Family:** `Alif`, `Maxim`, `STM32`.
2. **Board**, for that family: Alif `DK-B1`, `DK-E8`; Maxim `MAX78000FTHR`, `MAX32655FTHR`; STM32
   `NUCLEO-F756ZG`, `NUCLEO-F767ZI`, `NUCLEO-H563ZI`, `NUCLEO-H753ZI`.

Nothing else is asked: there is no Click, Pmod or part, and no choice of app.

## 2. Follow the family's skill

Load the family's skill (with your harness's skill tool; without one, read its `SKILL.md`, which is
installed next to this skill's folder). If it is not installed, report
`INCOMPLETE - skill <skill> missing` and stop. Then follow these of its sections, in order, with
the board from 1 and the changes below:

| Family | Follow | Skip |
|---|---|---|
| Alif | 3 Set up and check, 4 Build, 5 Flash, 6 Run and show the readings, 7 If something fails | 1 and 2 (the questions), the Click, the IIO device |
| Maxim | 2 Set up and check, 4 Build, 5 Flash, 6 Show it working, 7 If something fails | 1 (the questions), 3 (writing the app), the Pmod, the IIO app |
| STM32 | 3 Set up and check, 5 Build and flash, 6 Show it working, 7 If something fails | 1 and 2 (the questions), 4 (writing the app), the CN0414, the IIO app |

The changes, whatever the family:

- **No Click, Pmod or CN0414.** Wherever the family's skill reads a Click, Pmod or part README, or
  tells the user to fit one, leave that out. Only the board README applies. Its "Healthy output"
  is this skill's: the banner `*** hello world ***` and then `Hello, World! (#<n>)` once a
  second, the number going up by one.
- **The app is this skill's page**, not the family's: write it as step 3 says, in the folder
  that page names, and build the preset that page and the board README name.
- **Console only.** The app prints on the board's console, read with `serial-log` (the
  family's skill says how to tell the user to start it). Never start the IIO app.
- **Physical setup, once.** Send the family's setup message (cable, switches, `serial-log`), with
  the Click and Pmod lines left out, and carry on without waiting for a reply. The one exception is the
  Alif family's confirmation gates (a switch move, a RESET press): wait for the user's Done there.
- **Choosing the board is the go-ahead to flash.**

## 3. Write the app

Read the app page for the family (the table above) and write the files it lists in the folder it
names, `$CAPI_WORKSPACE/hello-world-<family>/`, so `capi-hello-world` and the other apps are left
alone. If the folder already exists, ask whether to overwrite it (yes or no). Follow the page
literally: the CMake order, the preset names and build folders and the printed strings all matter.
Do not copy another app as a shortcut.

## 4. Show it working

Read the new lines of `~/serial.log` after the flash, with the bounded commands the family's skill
gives (see its section 6), and show the user a few lines. The proof is the counter going up. If
the console is silent or shows garbage, follow the family's "If something fails" first, then try
once more.

## 5. Report

Start with the output contract line, then:

- The board, the app folder, the preset built, and whether it was flashed.
- A few console lines (the banner and the counter).
- What was not tested in this run, and anything that went wrong.

## Fallback

If the family's skill, the board README or a tool is missing, report `INCOMPLETE` with the first
missing item and stop. Do not install, download or clone anything.

## Limitations

- Covers hello world on every board in the table above; the validated boards are listed in each
  board's README.
- It follows the family skills' section numbers: if one of them renumbers its sections, update the
  table in 2.
- One board at a time. With two boards plugged in, give `serial-log` the port by hand.
