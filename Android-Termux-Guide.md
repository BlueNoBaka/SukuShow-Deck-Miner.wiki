# 在安卓端使用 Termux 运行本项目

本教程介绍如何在安卓手机上通过 Termux 运行本项目，包括环境搭建、文件挂载及模拟器运行步骤。

---

## 1. 安装 Termux

推荐从以下渠道下载安装 Termux：
- **[F-Droid](https://f-droid.org/packages/com.termux/)**（提供通用安装包）
- **[GitHub Releases](https://github.com/termux/termux-app/releases)**（提供通用及按 CPU 架构细分的安装包）

> **提示**：  
> - 两种安装包功能完全一致。  
> - 近几年主流安卓设备通常为 64 位 CPU，可优先选择 `arm64-v8a` 架构安装包（体积更小）。  

---

## 2. 安装 Python 与项目依赖

在 Termux 中，可以安装 **PyPy（推荐）** 或 **CPython**，两者都是 Python 解释器。  
若想在手机上进行批量模拟，建议优先选择性能表现更好的 **PyPy**。  

---

### 推荐方式：安装 PyPy

在 Termux 中执行以下命令：
```bash
pkg update
pkg install pypy3
pypy3 -m ensurepip
pypy3 -m pip install tqdm PyYAML sortedcontainers
````

说明：

* `pypy3` 对应 Python 3 版本的 PyPy。打成 `pypy` 的话则会安装 Python 2 版本，无法运行模拟器。
* 与 CPython 相比，PyPy 在大规模模拟时速度提升明显，同配置下可达到 CPython 的 2-3 倍速。

---

### 备用方式：安装 CPython

如果你更倾向使用常规的 Python（CPython），可以执行以下命令：

```bash
pkg update
pkg install python
pip install tqdm PyYAML
```
---

## 3. 挂载手机存储空间

执行：

```bash
termux-setup-storage
```

首次执行会弹出权限请求对话框，选择 **允许**。

挂载成功后，执行：

```bash
cd storage
ls
```

可以看到6个目录：

```bash
dcim       movies  pictures
downloads  music   shared
```

其中：

* `shared`：手机存储根目录（`/sdcard` 或 `/storage/emulated/0`）
* 其他目录对应手机根目录的同名文件夹

> **提示**：
>
> * Termux 中的 `downloads` 实际上是对手机存储根目录中 **`Download` 文件夹** 的符号链接。
> * 你只需将文件解压到手机自带的 **`Download` 文件夹** 中（文件管理器可直接访问），无需在手机根目录单独创建 `downloads` 文件夹。

> **本教程示例中将模拟器文件放置在 `downloads` 目录（即手机的 `Download` 文件夹）中。**

---

## 4. 下载模拟器及数据文件

1. 下载 [Release](https://github.com/BlueNoBaka/SukuShow-Deck-Miner/releases) 中的最新数据包，将 `SukuShow-Deck-Miner` 文件夹解压至 `Download` 文件夹。

2. （可选）下载最新的 [模拟器代码](https://github.com/BlueNoBaka/SukuShow-Deck-Miner/archive/refs/heads/main.zip)，解压并覆盖至 `Download/SukuShow-Deck-Miner` 文件夹。

---

## 5. 在 Termux 中运行模拟器

进入模拟器目录并运行：

```bash
cd ~/storage/downloads/SukuShow-Deck-Miner
pypy3 MainBatch.py
```
* 如果安装的是普通的 CPython，运行时需要将 `pypy3` 改为 `python`
* 例：`python MainBatch.py`

---

## 完成！

至此，模拟器已成功运行，后续可根据实际需求修改代码中的配置。  
推荐使用 [Acode](https://github.com/Acode-Foundation/Acode) 编辑代码，可以在手机上获得类似于 VS Code 的编辑体验。
