# QcomPmicHaptics

Pure-kernel Qualcomm PM8550B `HAP525_HV` SPMI LRA haptics driver (`PPID 0x7f0`/`0x7f1`/`0x7f2`).
Tuned to Xiaomi 13 `dtbo_003.dts` (`lra-period-us = 5882`, `f0 = 175 Hz`, `160..185 Hz`, `vmax = 1200..3600 mV`) with 16 KiB page-safe MMIO mapping.
Exports `QcomPmicHapticsActuatorOps` (`start`, `reset_cancel`, `enqueue_sample`, `cancel`) for pure-kernel CoreHaptics / Actuator playback.
Run host unit tests with `clang -std=c11 -Wall -Wextra -Werror -fsanitize=address,undefined tests/fuxi_haptics_host.c`.
