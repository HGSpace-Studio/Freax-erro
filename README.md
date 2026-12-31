# Freax-erro

Freax 错误码与问题反馈仓库：收集 Freax / freax 的错误码补充、遗漏的崩溃场景、复现步骤与日志。

- 完整系统：https://github.com/HGSpace-Studio/Freax-operating-system
- 公开内核：https://github.com/HGSpace-Studio/freax-kernel
- 官网：https://www.hgspace.work · Freax 板块 `Freax操作系统日志`
- 错误码目录：[Documentation/error-codes.md](https://github.com/HGSpace-Studio/freax-kernel/blob/main/Documentation/error-codes.md)（机器可读 [error-codes.tsv](https://github.com/HGSpace-Studio/freax-kernel/blob/main/Documentation/error-codes.tsv)）
- 崩溃界面说明：[Documentation/crash-screen.md](https://github.com/HGSpace-Studio/freax-kernel/blob/main/Documentation/crash-screen.md)

## 统一黑屏崩溃界面

内核 panic 与用户态崩溃都显示纯黑屏，固定文案：

```text
Your system has encountered a problem :(
```

- 内核崩溃：错误码前带 `kernel `，例如 `kernel FX-CPU-2002`、`kernel FX-PANIC-9999`。
- 用户态崩溃：错误码前带 `System `，例如 `System FX-USER-6051`（应用段错误）、`System FX-USER-6055`（无法启动）。
- 普通系统调用失败仍返回负 errno，不占用 `FX-*` 编号。

## 如何提交错误 / 复现

1. 打开 [Issues](https://github.com/HGSpace-Studio/Freax-erro/issues/new/choose)，选择「错误报告 / 复现提交」。
2. 抄下屏幕上的完整错误码（包含 `kernel` 或 `System` 前缀）与版本号（`cat /proc/version`）。
3. 按 [docs/reproduction-guide.md](docs/reproduction-guide.md) 提供最小复现步骤、触发命令、串口日志（`serial.log`）、截图与硬件/虚拟机配置。
4. 如果错误码目录缺少对应条目，或两个错误码原因/处理方式相同应合并，请直接说明建议的新编号与分类。

## 提交时请包含

- 错误码与完整黑屏文案（例如 `System FX-USER-6051`）
- Freax 版本、FX ABI 版本、内核 tag / 提交哈希
- 宿主机与虚拟机信息（QEMU 版本、机型、内存、vCPU、显卡、设备参数）或实体机型号
- 触发步骤（越短越好，能稳定复现最佳）
- 串口完整日志；没有串口时请给截图与 `dmesg` 可见内容
- 最近改动过的程序、驱动、文件系统或镜像来源

## 目录约定

- `FX-<AREA>-<NNNN>` 为错误码格式；已发布编号永不复用、不重新解释。
- 用户态崩溃码使用 `FX-USER-6050..6056`，界面显示为 `System FX-USER-xxxx`。
- 原因与处理方式相同的错误码会合并为官网同一篇文章维护；新发现场景由社区补充后由维护者登记。

## 许可

提交到本仓库的复现步骤、日志与说明默认用于改进 Freax 文档与错误码目录；请勿提交密码、密钥、个人隐私或未授权内容。
