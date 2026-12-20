# LLVM BOLT 尾块复制的预算与选点

**[下载完整作业包（ZIP，约 96 MiB）](https://github.com/zruyi-ll/llvm-bolt-budgeted-taildup/releases/download/v1.0/bolt-taildup.zip)** · [设计文档](design.pdf) · [代码补丁](bolt-budgeted-taildup.patch)

完整包包含代码补丁、Docker 镜像、测试程序、一键脚本、设计报告和两台机器的逐轮测量数据。GitHub 自动生成的 Source code 压缩包只包含此页的仓库文件。运行实验请下载上方的 **bolt-taildup.zip**。

## 快速验证

解压压缩包，进入 **02_Docker** 文件夹。实验使用 CPU，镜像平台为 Linux x86-64。

- Windows 启动 Docker Desktop，选择 Linux 容器，双击 run.cmd。
- Linux 执行 bash run.sh。

脚本导入镜像，检查 BOLT 改写后的程序，再运行 SQLite 测试。出现 SUBMISSION_CHECK_PASSED 表示快速检查通过。日志写在同目录的 runs 文件夹中。

## 复测 20 轮

在 02_Docker 文件夹中按操作系统选择以下命令。

**Windows PowerShell**

    powershell -NoProfile -ExecutionPolicy Bypass -File .\run.ps1 -Benchmark -Rounds 20

**Linux**

    bash run.sh --benchmark --rounds 20

## 实验设计

多个分支共用同一段返回指令时，复制一份结尾可以让其中一条路径少执行一次跳转。新模式为每个函数设置累计复制预算，按每字节预计收益挑选位置，复制后重新计算剩余位置的分数。候选覆盖率低于默认门槛 1% 时跳过复制。

在小程序上，两种选法均只能复制 13 字节。按收益选择相对按布局顺序选择，在 Xeon 和 Ryzen 上分别少用 11.42% 和 8.64% 的时间。原版 cache 复制了 26 字节，在 Xeon 上用时更短。SQLite 默认配置跳过复制，关闭门槛后的对照见设计文档第 5 节。

## 代码与数据

- LLVM 基线为 [4bc2ce747936](https://github.com/llvm/llvm-project/tree/4bc2ce747936c54f463529706f197a26f7a913ad/bolt)。补丁应用步骤见 01_代码补丁 中的说明。
- 启用参数为 --tail-duplication=budgeted。
- 03_设计文档 中的源码包保存两台机器的逐轮数据，分别位于 results/final 和 results/ryzen。

完整作业包 SHA-256

    7c60d06393400227f35d7d8895751d4ffff94c4d661e7a43949008c32ee5f6c7
