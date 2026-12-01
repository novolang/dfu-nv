# Changelog

All notable changes to dfu-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-12-02

### Changed

- The dependency range of crc-nv is `^0.2.0`, and that of frame-nv is `^0.1.10`, the release that asks for it: one version of crc-nv is built into a program, so the two ranges move together.  `dfucrc` calls `crc.crc32()`, which crc-nv 0.2.0 keeps, and the CRC-32 of `123456789` is 0xCBF43926 before and after, pinned by `tests/dfuhost_tests.nv`.  No signature and no answer changes.

## 0.1.0 — 2026-11-03

### Changed

- Internal: ladders rewritten as match. The byte faces, the opcode, result and state names, the DfuSe and serial dispatch and the DFU request table read as one match on the index, the opcode or the request code, with a guard where an arm has a second condition. No signature, constant or behaviour changed.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-13

The implementation.  Every `todo()` under `src/` has a body, `stability`
is `experimental`, and the eight modules declare what 0.0.1 declared —
with one effect row that had to move, below.  All seven suites under
`tests/` pass, and two of them are new: `dfu_edge_tests.nv` and
`dfuhost_edge_tests.nv`.

### Changed

- **`dfuhost`'s four file functions declare `[fs]`, not `[io]`.**  The
  bodies open, read, write and flush through `std.fs`, and novo splits
  `[fs]` out of `[io]` and refuses a body that uses one under a row
  that names the other (E3001, on all four).  A `todo()` performs
  nothing, which is why the interface release could say `[io]`.
  Measured: the shipped `dfuhost_tests.nv` still declares its test
  functions `[io]`, calls all four, and passes unchanged, and the
  module's own doc examples gained the `fs` their `main` needs.
- **The lock file moves crc-nv 0.1.5 to 0.1.6, and the move is
  load-bearing.**  A device build compiles every module of every
  dependency, so the probe's closure carries `dfucrc`'s crc-nv; crc-nv
  0.1.5 builds its tables with lists and `list.push` at
  `@tier(embedded)`, and the same probe build against it stops with
  nine E4000 tier errors in `crc.nv` itself.  crc-nv 0.1.6 is the
  release that fixes it — filed as
  `crc-nv-does-not-build-for-a-device`.  No requirement in the manifest
  changed.
- **`usb-nv` moves from the registry's 0.0.1 to `../usb-nv` by path,
  and its range from `^0.0.1` to `^0.1.0`.**  Two changes rather than
  one: a `0.0.x` caret admits exactly that release, so the new range
  could not have seen usb-nv 0.1.0 at all.
- `novo` floor `>= 0.11` → `>= 0.20.2`, the version the implementation
  is verified against.
- **`dfuimg` refuses a signed image as an unsupported flag**
  (`DfuUnsupportedFlag`), not as `DfuSignatureMissing`: the flag check
  one branch above already excludes a signed image, so the signature
  branch was unreachable and is gone.  The variant stays for callers
  that check a signature themselves.
- The redundant boolean comparisons — `x == false` for `not x` — in the
  six files the release shipped (59 sites, all present at 0.0.3) and
  seven more written the same way under `src/`.  No predicate changed.
- **Six modules now `use dfuerr`** — every module that names the
  `DfuError` it declares and does not have the module itself: `dfuimg`,
  `dfustate`, `dfuse`, `dfuserial`, `dfuhost` and `dfuusb`.  A build
  resolves a name from the modules its compilation unit holds, and the
  README's device command —
  `novo build --target=nrf52-qemu tests/embedded_probe.nv` — holds only
  `dfustate` and `dfuimg`: both write `?DfuError` in their signatures
  and neither said where the type comes from, so the build stopped with
  E2033 (`DfuError`) and E2003 (its constructors) before it ever
  reached a device.  The same command against the 0.0.3 tree — `src/`
  and `tests/` from HEAD, the 0.20.2 toolchain — fails with the same
  errors, so the sentence it sits under was false in the release that
  shipped it.  `dfuhost`, `dfuse`, `dfuserial` and `dfuusb` name the
  type as well and gained the line for the same reason.  With them in
  place the command builds the probe: `.data + .bss` 4,304 B, `program`
  1,728 B, `F: no allocation after init`, `embedded_probe.elf` written.

### Fixed

- **A serial frame is sized for the MTU.** `dfuserial.payload_per_frame` subtracted a fixed 7 bytes of framing, but the length prefix grows at 128 payload bytes and COBS adds a code byte for every 254, so from an MTU of 136 the payload it answered encoded to more than the MTU (504 at MTU 512 encodes to 515 bytes). It now answers the largest payload whose encoded frame fits, and 0 where none fits.

### Known

- **The publish shard is unmeasured.**  `novo pkg publish --dry-run
  --allow-dirty` refuses at `novo.toml:66:1` — a published package may
  not depend on a path — so the dry-run, the tarball, the coverage
  gate, the doc build and the registry round trip did not run.  Every
  other check below was measured with the path dependency in place.
- **Frame sizing is written down, not read from frame-nv.**  A device
  build skips the bytes prelude that module's `Cursor` is declared in,
  and `dfuserial` is in the probe's closure, so `frame.max_encoded_len`
  cannot be called from there.  `payload_per_frame` carries the same
  arithmetic, and `tests/dfu_edge_tests.nv` checks it against
  `frame.max_encoded_len` for every MTU up to 700 and for six longer ones.
- **`DfuSourceUnreadable` carries write failures too.**  The four file
  functions answer through one variant whose sentence is "the firmware
  file could not be read: <path>", so a refused write and an unflushed
  file report as read failures.  The path is always named, which is
  what a caller needs; the verb is wrong.
- **`DfuSignatureMissing` is the one variant this package never
  constructs.**  The signature slot is a slot, and nothing here checks
  one.
- **Two lines no suite reaches**, `dfuserial.nv:388` and
  `dfustate.nv:433`.  Each is the tail its type requires — a total
  `rsp_byte`'s last `0`, and `step`'s refusal — and each is unreachable
  because a table above handles every input the type admits.  Each
  carries a `// cov: skip` marker naming that reason.
- **One lint warning is left standing.**  `tests/embedded_probe.nv:76`
  compares a magic byte as `0x4E` (`char-literal`).  The line is
  unchanged from 0.0.3, in a shipped test file, and the rule fires on
  it at HEAD too, so it is recorded rather than touched.
- The PATH dependency, the `core` layer, the device claim, the
  signature slot, `novo flash` beside this and the two missing rows
  are as 0.0.1's Known described them.

## 0.0.5 — 2026-10-28

The dependency requirement is raised: `usb-nv` from ^0.0.1 to ^0.0.4.  The newest version of each builds with no migration warning under the 0.22.0 compiler, and the older one drew E2050, E2052 or E2055 warnings into this package's build.  No signature and no behaviour changed.

## 0.0.4 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.3 — 2026-09-25

The package builds with novo 0.11.  Every body is still `todo()`.

- The lock file moves cobs-nv 0.1.4 to 0.1.5, crc-nv 0.1.4 to 0.1.5,
  frame-nv 0.1.4 to 0.1.7, leb128-nv 0.1.5 to 0.1.7, varint-nv 0.1.4 to
  0.1.6 and zigzag-nv 0.1.4 to 0.1.5.  frame-nv 0.1.4, leb128-nv 0.1.5
  and varint-nv 0.1.4 write into lists through names that are not
  declared `var`, which novo 0.11 refuses (E2038), so this package did
  not build with novo 0.11 against them.  No requirement in the manifest
  changed.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-12

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `dfustate` — the ten states, the eight requests, the sixteen status
  codes, `DfuStatus` with its twenty-four-bit poll timeout, `DfuStep`,
  the state transition table as `request_allowed`, and the block
  arithmetic including the sixteen-bit block number's limit.
- `dfuimg` — the image header, the six checks `can_commit` makes before
  anything is erased, the signed region as a predicate, and
  `DfuReceive` for a transfer in progress.
- `dfuusb` — the class triple, the functional descriptor, the class
  requests as control transfers, the bridge to `dfustate`, and the two
  enumerations a DFU device has.
- `dfuserial` — the ten opcodes, `DfuSerialReq` and `DfuSerialRsp`,
  `DfuSerialXfer` with SELECT as its resume point, and the object-size
  and frame-size arithmetic.
- `dfuse` — DfuSe's four commands, its block-2 data numbering, the
  reach of plain DFU that decides whether it is needed, and the DFU
  file suffix.
- `dfucrc` — the one module that reaches crc-nv.
- `dfuerr` — one error type, with `is_pre_erase` and `is_retryable`.
- `dfuhost` — the `host` module: `DfuTransport[e]`, `DfuPlan` for
  either wire, and reading the firmware file, `[io]`.

### Known

- **The load-bearing interface is `DfuStep.wait_ms`.** DFU's whole
  back-pressure is `bwPollTimeout`, and a design that returns
  `Result<(), _>` from a block write has nowhere to put it — so every
  implementation that starts that way hides a sleep in its transport
  and ignores the device's own number. Here the machine answers the
  deadline and the caller waits, which also keeps the module `core`.
- **The layer is `core` with one `host` module**, not the plan's
  `host`: a bootloader is the half that has to be right.
- **`usb-nv` is a PATH dependency** while the two are developed
  together, and `novo pkg publish` refuses one. The published line is
  `usb-nv = "^0.0.1"`, and usb-nv has to reach the registry first.
  `dfustate` names no usb-nv type on purpose, so the state machine
  stays transport-independent and the serial bootloader drives the
  same one.
- **A `@value` struct cannot be a `Result` or optional payload**
  (E2015), so `status_decode`, `header_decode`, `req_decode` and
  `rsp_decode` all answer a zeroed value with a `check_*` beside them.
- **The signature slot is a slot.** No cryptography here; what is
  fixed is the signed region, so two implementations cannot disagree
  about what was signed. ed25519-nv is the package named for the
  signature itself.
- **The device claim covers `dfustate` and `dfuimg`** and
  `tests/embedded_probe.nv` builds them for a Cortex-M4. `dfucrc` is
  deliberately outside it, which is why every other module takes a CRC
  as an `Int` the caller supplies.
- **`novo flash` is the development path and this is the field one.**
  probe-rs over SWD with a debugger attached, against a device running
  its own bootloader over a transport it has anyway. The README says
  where each belongs.
- **Two missing rows**: a firmware-signing tool to pair with the
  signature slot, and a delta format for `DFU_IMG_DELTA`, which is a
  flag with no package behind it.
- Cryptography, compression, a flash driver and a DfuSe implementation
  are deliberately outside.
