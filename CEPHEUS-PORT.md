# cepheus 移植工作区

本仓库 fork 自 `Evsio0n/instantnoodle-xnu`（HackiOS），用于把 UEFI + XNU 移植到
Xiaomi Mi 9（cepheus / SM8150）。

目标产物：一个自包含的 `cepheus-uefi.img`，由 `fastboot boot` 加载，整机跑在内存里，
不写闪存。

阶段见 hackios-prep/PLAN.md 的 M0-M5。
