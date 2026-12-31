# Freax 复现步骤指南

提交错误时，最有价值的是「别人照着做也能复现」的最短路径。

## 1. 记录黑屏信息

- 抄下完整错误码，包含前缀：内核为 `kernel FX-...`，用户态为 `System FX-...`。
- 记录固定文案：`Your system has encountered a problem :(`。
- 记录屏幕上的其他信息：应用路径、退出码、重启次数、寄存器/回溯（如果显示）。

## 2. 记录版本与环境

```sh
cat /proc/version
cat /proc/abi      # 如果存在，记录 ABI 版本
cat /proc/cpuinfo | head
cat /proc/gpu      # 记录显卡驱动与 virgl 状态
```

虚拟机请记录：QEMU 版本、机型（q35/pc）、固件（OVMF/BIOS）、内存、vCPU、磁盘控制器、显卡与网卡参数。
实体机请记录：CPU、内存、显卡、存储、Wi-Fi/网卡型号与固件版本。

## 3. 获取串口日志

QEMU 推荐用串口文件或 socket 启动，例如：

```sh
qemu-system-x86_64 -machine q35 -m 2G -smp 2 \
  -drive file=freax.img,format=raw \
  -serial file:serial.log -display none -no-reboot
```

崩溃后把 `serial.log` 尾部完整附在 Issue 中；不要只截一行错误码。

## 4. 最小复现

- 用最短步骤，不要包含无关操作。
- 若是应用崩溃，给出应用路径、参数、输入文件与退出码（如 139 / 127）。
- 若是内核崩溃，给出触发命令、加载的驱动/模块与最近改动。
- 若能提供最小镜像或最小测试脚本，请说明生成命令（不要上传含隐私的大镜像）。

## 5. 复现结果检查

- 重新启动后再试一次，确认是否 100% 复现或偶发。
- 若是用户态受监管应用：连续崩溃 3 次或 exec 失败（127）会进入黑屏 `System FX-USER-xxxx`。
- 若是普通 CLI 进程单次段错误：进程被终止但系统不一定黑屏；请注明「单次进程崩溃」还是「桌面恢复黑屏」。

## 6. 建议补全错误码

如果你发现的情况不在目录中，请在 Issue 里写明：

- 建议归属子系统（BOOT/CPU/MEM/SCHED/LOCK/USER/FS/DRV/NET/SEC/ABI/PANIC）
- 触发条件、屏幕提示建议、处理建议
- 是否与已有错误码原因/处理方式相同（相同则建议合并文章，不新增编号）
