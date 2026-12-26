# llvm-loongarch-build

[![Build LLVM for LoongArch64](https://github.com/lsyes/llvm-loongarch-build/actions/workflows/build-llvm-loongarch64.yml/badge.svg)](https://github.com/lsyes/llvm-loongarch-build/actions/workflows/build-llvm-loongarch64.yml)

使用 GitHub Actions 交叉编译最新的 LLVM 工具链（默认跟踪 `main` 分支），产物运行在 LoongArch64（新世界）Linux 上。

## 包含内容

- Clang、clang-tools-extra（含 clangd、clang-tidy 等）、LLD 和常用 LLVM 工具
- compiler-rt、libunwind、libc++abi、libc++
- 默认后端：LoongArch、X86、AArch64、RISCV、BPF

不包含 LLDB。

## 系统要求

- LoongArch64 **新世界**系统，旧世界系统无法直接运行
- glibc 版本不低于包内 `BUILD_INFO.txt` 中 `requires:` 一行的要求
- 编译程序需要系统的 glibc 开发包和 GCC。Debian 系可执行：

```bash
sudo apt install build-essential zlib1g libzstd1
```

## 安装

从 [Releases](https://github.com/lsyes/llvm-loongarch-build/releases) 页面下载压缩包和对应的 `.sha256` 文件，然后校验并解压：

```bash
sha256sum -c llvm-loongarch64-*.tar.xz.sha256
mkdir -p ~/.local/opt
tar -xf llvm-loongarch64-*.tar.xz -C ~/.local/opt
export PATH="$HOME/.local/opt/llvm-loongarch64/bin:$PATH"
clang --version
```

整个目录可以放在任意位置，移动时请保持目录结构完整。

## 使用

默认使用系统的 libstdc++，链接器默认为 LLD：

```bash
clang++ -O2 hello.cpp -o hello
```

使用自带的 libc++：

```bash
LLVM_DIR="$HOME/.local/opt/llvm-loongarch64"
clang++ -stdlib=libc++ --rtlib=compiler-rt --unwindlib=libunwind hello.cpp -o hello \
  -Wl,-rpath,"$LLVM_DIR/lib/loongarch64-unknown-linux-gnu"
```

## 自行构建

Fork 本仓库并启用 Actions，然后进入 **Actions → Build LLVM for LoongArch64 → Run workflow**。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `llvm_ref` | `main` | llvm-project 分支名或完整 commit SHA |
| `targets` | `LoongArch;X86;AArch64;RISCV;BPF` | 要启用的 LLVM 后端 |
| `debian_suite` | `forky` | 构建 sysroot 使用的 Debian 版本 |

| 触发方式 | 结果 |
| --- | --- |
| 手动运行 | 上传 artifact 并发布 Release |
| 定时（每周六 02:00，UTC+8） | 上传 artifact 并发布 Release |
| 推送 workflow 文件的修改 | 仅上传 artifact |

## 构建流程

1. 解析并固定 llvm-project 的 commit。
2. 用 Ubuntu 26.04 自带的 Clang 和 LLD 构建宿主端工具链。
3. 制作 Debian loong64 sysroot。
4. 用第 2 步的 Clang 和 LLD 交叉编译工具链及运行时库。
5. 用 QEMU 做冒烟测试，打包发布。

## 许可证

本仓库的构建脚本采用 [GPL-3.0](LICENSE) 许可证。构建出的 LLVM 工具链遵循其上游许可证（Apache-2.0 WITH LLVM-exception）。
