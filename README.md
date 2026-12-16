# Algorithm-quizzes

C++ 面试算法刷题记录：**白天 20 分钟写思路卡（`notes/`），代码放到 `solutions/`**。
配合 12 周 C++ 换岗计划使用，目标：2 月底投递前过完 Hot 100 前 60 题（外加手写五件套在 cpp-labs）。

## 目录结构

```
notes/        白天只想思路时写的卡片：题目 / 思路 / 复杂度 / 坑
solutions/    可编译的 C++ 题解，单文件自带 main + assert
README.md     进度总表
```

## 命名规范

- 文件名：`4位题号-小写英文短横线`，例：`0020-valid-parentheses.cpp`
- 面试经典题（非 LeetCode 编号）：`cci-01-01-is-unique.cpp`
- 一题一个 `.cpp`，单文件 `g++` 直接编译，不进构建系统

## 编译运行

```bash
g++ -std=c++17 -g -O1 -Wall -Wextra -fsanitize=address,undefined \
    solutions/0020-valid-parentheses.cpp -o /tmp/p && /tmp/p && echo PASS
```

## 进度

| 题号 | 题目 | 难度 | 考点 | 日期 | 状态 |
|---|---|---|---|---|---|
| 0001 | Two Sum | 简单 | 哈希 | 2026-12-15 | 思路 ✅ / 待写码 |
| 0020 | 有效的括号 | 简单 | 栈 / 哈希映射 | 2026-12-16 | 思路 ✅ / 待写码 |
| cci-01-01 | isUnique | 简单 | 位运算 / 哈希 | 2024-06 | 已实现（旧） |
| cci-01-05 | oneEditAway | 中等 | 双指针 | 2024-06 | 已实现（旧） |

> 状态约定：`思路 ✅` = `notes/` 有卡片；`已实现` = `solutions/` 有可编译通过 `assert` 的代码。
> 新增一题就在表格加一行，同时提交对应文件。

## 每日节奏

1. **白天碎片 20′**：只写 `notes/NNNN-slug.md`（题目链接、思路 3 行、复杂度、坑），不写代码
2. **周末 30′**：把本周卡片写成 `solutions/NNNN-slug.cpp`，`assert` 跑通后提交
3. **commit**：`docs(0020): valid parentheses notes` / `feat(0020): stack solution`

## 相关仓库

- [cpp-labs](https://github.com/Gao123-help/cpp-labs)：手写 STL / 并发 / 网络 lab
- [mini-futures](https://github.com/Gao123-help/mini-futures)：低延迟撮合引擎主项目
