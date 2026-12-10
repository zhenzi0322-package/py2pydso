<div align="center">
  <img src=".github/readme/py2pydso-banner.svg" alt="py2pydso" width="720">
</div>

<p align="center">
  <a href="https://pypi.org/project/py2pydso/"><img src="https://img.shields.io/pypi/v/py2pydso.svg" alt="PyPI version"></a>
  <a href="https://pypi.org/project/py2pydso/"><img src="https://img.shields.io/badge/Python-3.8~3.14-3776AB?logo=python&logoColor=white" alt="Python"></a>
  <a href="https://github.com/zhenzi0322-package/py2pydso/releases"><img src="https://img.shields.io/github/v/release/zhenzi0322-package/py2pydso?include_prereleases" alt="Release"></a>
  <a href="https://github.com/zhenzi0322-package/py2pydso/blob/master/LICENSE"><img src="https://img.shields.io/pypi/l/py2pydso.svg" alt="License"></a>
</p>

> 将 `Python` 源文件编译为 `.pyd` / `.so` 原生扩展，以便分发和保护源代码。

---

## ✨ 特性

- 🔒 **源码保护** — 将 `.py` 编译为 `.pyd` / `.so` 原生扩展，不暴露源码
- 📦 **三种编译模式** — 单文件 / 模块目录 / 完整 wheel 包
- 🗂️ **智能过滤** — 自动保留 `__init__.py` 等元文件，支持自定义排除
- 📝 **类型提示** — 可选生成 `.pyi` 存根文件，保留 IDE 补全体验
- 🛡️ **加固编译** — `--harden` 隐藏内部符号并剥离调试信息，增加逆向难度
- 🌍 **跨平台** — 工具本身支持 Windows（`.pyd`）/ Linux / macOS（`.so`）

---

## 平台支持

| 平台 | 预编译 wheel | 说明 |
|------|--------------|------|
| Linux (x86_64) | ✅ CPython 3.8 – 3.14 | 由 `ubuntu-24.04` 构建，具体标签以 Release 资产为准 |
| Windows (amd64) | ✅ CPython 3.8 – 3.14 | 由 `windows-latest` 构建，使用 MSVC |
| macOS | ⚠️ 未预编译 | 工具支持 `.so` 编译，可从源码仓库自行构建 |

> `pip` 会根据当前 Python 版本和平台自动选择合适的 wheel。若版本不匹配（例如 Python 3.11 安装 `cp310` wheel），需安装与解释器对应的版本。

---

## 安装

```bash
pip install py2pydso
```

验证安装：

```bash
python -m py2pydso --help
```

也可以从 [GitHub Releases](https://github.com/zhenzi0322-package/py2pydso/releases) 下载对应平台的 `.whl` 后本地安装：

```bash
pip install py2pydso-1.4.6-cp310-cp310-win_amd64.whl
```

### 依赖

`py2pydso` 在构建 wheel 包（`package` 子命令）时会自动安装或使用以下依赖：

| 依赖 | 用途 |
|------|------|
| `Cython` | 将 `.py` 转译为 C 代码并编译为原生扩展 |
| `setuptools` | 驱动编译流程 |
| `mypy` | 通过 `stubgen` 生成 `.pyi` 类型提示文件（指定 `--pyi` 时使用） |
| `tomli` | 解析 `pyproject.toml`（Python < 3.11） |

### C 编译器

编译原生扩展需要 C 编译器：

- **Windows**：[Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)（勾选 “C++ build tools”）
- **macOS**：`xcode-select --install`
- **Linux**：`sudo apt install build-essential gcc`

---

## 使用方式

### 1. 编译单个文件

```bash
# 输出到源文件同目录（demo.pyd 或 demo.so）
python -m py2pydso file -i demo.py

# 同时编译多个文件
python -m py2pydso file -i demo.py utils.py config.py

# 统一输出到指定目录
python -m py2pydso file -i demo.py utils.py -o output

# 同时生成 .pyi 类型存根
python -m py2pydso file -i demo.py --pyi
```

### 2. 编译模块目录

```bash
python -m py2pydso module -i utils -o output
python -m py2pydso module -i utils tools helpers -o output --pyi
```

输入：

```
utils/
  __init__.py
  __main__.py
  tools.py
  config.py
```

输出：

```
output/
  utils/
    __init__.py      ← 原样保留
    __main__.py      ← 原样保留
    config.py        ← 通过 --exclude-files 保留
    tools.pyd        ← 编译产物
    tools.pyi        ← 指定 --pyi 时生成
```

- `__` 开头的 `.py` 文件自动保留，不参与编译
- 支持子目录递归编译
- 可用 `--exclude-files` 指定额外保留的原始 `.py` 文件

### 3. 构建完整 wheel 包

```bash
python -m py2pydso package -m <module_name>
```

常用选项：

```bash
# 生成 .pyi 类型提示
python -m py2pydso package -m <module_name> --pyi

# 指定输出目录
python -m py2pydso package -m <module_name> -o /path/to/wheelhouse

# 排除指定文件不编译
python -m py2pydso package -m <module_name> --exclude-files config.py constants.py

# 加固编译：隐藏内部符号 + 剥离调试信息
python -m py2pydso package -m <module_name> --harden

# 不编译，直接打包纯 Python wheel
python -m py2pydso package -m <module_name> --no-compile

# src 布局项目
python -m py2pydso package -m <module_name> --src-dir src

# 复制 setup.py 依赖的额外目录
python -m py2pydso package -m <module_name> --extra-dirs libwebp third_party

# 显示详细编译日志
python -m py2pydso package -m <module_name> -v
```

输出：

- 编译模式：`<package_name>-x.x.x-cpYY-cpYY-<platform>.whl`
- `--no-compile` 模式：`<package_name>-x.x.x-py3-none-any.whl`

---

## 公共参数

| 参数 | 适用命令 | 说明 |
|------|----------|------|
| `-m` / `--module` | `package` | 要编译的模块目录名（必填） |
| `--src-dir` | `package` | 源码根目录，默认 `.`；src 布局使用 `--src-dir src` |
| `--extra-dirs` | `package` | 需复制到临时目录的额外目录，可多个 |
| `-i` / `--input` | `file`、`module` | 输入路径，可指定多个，空格分隔 |
| `-o` / `--output` | `file`、`module`、`package` | 输出目录 |
| `--exclude-files` | `module`、`package` | 排除不编译的文件，按相对路径匹配，保留原始 `.py` |
| `--pyi` | `file`、`module`、`package` | 生成 `.pyi` 类型存根，默认关闭 |
| `--harden` | `file`、`module`、`package` | 隐藏内部符号并剥离调试信息 |
| `--no-compile` | `package` | 打包纯 Python wheel，不生成 `.pyd/.so` |
| `-v` / `--verbose` | `package` | 显示详细编译输出 |

查看完整帮助：

```bash
python -m py2pydso --help
python -m py2pydso file --help
python -m py2pydso module --help
python -m py2pydso package --help
```

---

## `--harden` 加固说明

| 层级 | GCC / Clang（Linux / macOS） | MSVC（Windows） |
|------|------------------------------|----------------|
| 符号隐藏 | version script，仅导出 `PyInit_*` | 无编译期支持，依赖 `strip` |
| 符号剥离 | `strip --strip-unneeded` | 需手动安装 MinGW `strip`，未安装则跳过 |

效果：

- 用 `nm` / `dumpbin /exports` 查看时，内部函数符号不再可见
- 文件体积减小（去除调试段）
- 逆向工具无法通过符号表快速定位函数

> `--harden` 不影响 Python 层功能，模块加载和调用完全正常。本仓库发布的 wheel 已启用该选项。

---

## 常见问题

**Q：导入时报 `ImportError: DLL load failed` 或 `wrong ELF class`？**  
A：通常是 wheel 与 Python 版本 / 平台 / 架构不匹配。请确认使用 `python -m pip install py2pydso` 安装与当前解释器对应的 wheel。

**Q：macOS 没有预编译 wheel 怎么办？**  
A：可基于内部源码仓库按 `package` 命令自行构建 `.so` wheel。

**Q：为什么 IDE 仍能看到补全？**  
A：wheel 中包含 `.pyi` 类型存根文件，可在不暴露源码的前提下保留补全与类型提示。

---

## 许可

本项目使用 [MIT License](LICENSE)。

## 相关链接

- [PyPI](https://pypi.org/project/py2pydso/)
- [GitHub Releases](https://github.com/zhenzi0322-package/py2pydso/releases)
- [在线文档](https://tool.long920.cn/py2pydso)
