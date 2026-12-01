# Week1 实验报告

## 1. 实验任务
1. 完成 Ubuntu 20.04 系统的安装与基础配置（通过 VMware 虚拟机实现）。
2. 安装 VSCode 并配置 C++ 开发环境，成功运行 Hello World。
3. 学习并使用 Git 进行代码版本管理。
4. 学习 Markdown 语法并编写本报告。

## 2. 实现过程 (含主要步骤与截图)

### 2.1 虚拟机与 Ubuntu 环境搭建
由于 C 盘空间不足，采用 VMware 虚拟机替代双系统方案，将虚拟机文件存放在 D 盘。
完成系统安装后，进行了换源（清华源）并安装了 `git`、`vim`、`curl`、`build-essential` 等基础工具。
![Ubuntu桌面截图](../.vscode/images/ubuntu.png)

### 2.2 VSCode 安装与 C++ 环境配置
在 Ubuntu 中安装 VSCode，并在扩展商店搜索安装了 `C/C++` 插件。
![VSCode 插件截图](../.vscode/images/c++_extenstion.png)

新建 `main.cpp` 并编写 Hello World 代码。点击运行按钮，选择 `C/C++: g++ 生成和调试活动文件`，成功在终端输出结果。
![Hello World 成功运行截图](../.vscode/images/run_vscode.png)

### 2.3 Git 基础操作
在代码目录中初始化 Git 仓库，配置用户名与邮箱，并将代码添加到暂存区并提交。
![终端运行 Git 命令截图](../.vscode/images/git.png)

## 3. 遇到的问题与解决方法
**问题：** 第一次在 VSCode 中运行 C++ 代码时，底部终端报错 `undefined reference to std::ios_base::Init()`，提示 `ld returned 1 exit status`。
![gcc报错截图](../.vscode/images/error.png)
*   **原因分析：** 截图顶部弹窗显示使用了 `gcc build active file`。`gcc` 是 C 语言编译器，而 C++ 代码（如使用了 `iostream`）需要调用 C++ 标准库，必须使用 `g++` 才能正确链接。
*   **尝试过程：** 删除了之前错误生成的 `.vscode` 配置文件夹。
*   **解决方法：** 再次点击运行按钮，在下拉菜单中**重新选择了 `C/C++: g++ build and debug active file`**（指定使用 `/usr/bin/g++`），代码顺利编译并输出了正确结果。

## 4. 总结与心得
通过本周的实训，我掌握了 Linux 基础环境的搭建。虽然因为硬盘空间问题没有直接装双系统，但通过 VMware 虚拟机同样体验了 Ubuntu 的完整生态，并且更加安全、方便备份。
在 VSCode 配置过程中，我深刻体会到了 C 语言与 C++ 编译器的区别（gcc 与 g++），学会了如何根据报错信息去排查 `tasks.json` 的配置问题。最后，熟悉了 Git 的 `init/add/commit/push` 基础工作流，为后续的代码版本控制打下了基础。Markdown 的语法也非常简洁，很适合用来记录开发过程。