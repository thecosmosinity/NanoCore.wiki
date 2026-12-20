# NanoCore iPod Diagnostics Compatibility

Test matrix for iPod diagnostics boot combos and menu routines on NanoCore (images omitted).

## Boot Key Combos

| Combo Held at Boot | Result | Notes |
| --- | --- | --- |
| Retail | Nothing | No mode triggered |
| Select + Prev | Boots Diag | Diagnostic menu loads |
| Select + Play | Crashes (Disk) | Prior crash logs already captured |
| Select + Next | Unclear / RetailOS | Logs "scan mode" in console, then boots RetailOS (or does nothing on first pass) |
| Select + Menu | Works | Waits ~2 s, then re-reads keys |

## Diagnostics Menu Tests

| Test | Status | Behavior & Notes |
| --- | --- | --- |
| FiveInOne | Works | Completes normally |
| KeyTest | Works | Completes after running test |
| FlashScan | Works (hangs after) | Finishes test, then emulator hangs and ignores Menu |
| PowerTest | Hang | Stalls with no output (~5 min wait) |
| wheeltest | Works | Completes normally |
| touchwheelid | Unverified | Appears to work, needs confirmation |
| linein | No response | Does nothing, including after pressing Center |
| status | No response | Appears to stall/do nothing |
| HDSpecs | Crash | Invalid memory read (`UC_ERR_READ_UNMAPPED`) at `0x40020000` (`pc=0x4000ef18`) |
| PattenTest | Hang / white screen | Displays white screen with no progression |
| SleepShort | Shuts down | Powers off and does not wake back up |
| Reset | Works | Returns to diagnostics home screen |

## Known Blockers to Track

* **MMIO / Storage reads:** `HDSpecs` faults on an unmapped read at `0x40020000`, and `Select + Play` (Disk) crashes.
* **Post-test state & power stubs:** `FlashScan` locks input after finishing, while `PowerTest`, `PattenTest`, and `SleepShort` indicate missing power/LCD/wake handling.