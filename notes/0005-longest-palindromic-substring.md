# 0005. 最长回文子串（Longest Palindromic Substring）

- 难度：Medium
- 标签：字符串 / 中心扩展 / 动态规划
- 一句话思路：回文串一定有中心，**枚举 2n-1 个中心、向两侧扩到不能扩**；DP 是备选，复杂度更差。

---

## 题目要点

给字符串 `s`，返回 `s` 中最长的回文**子串**（连续），`s.size() <= 1000`。

- `"babad"` → `"bab"` 或 `"aba"`（多解，任一即可）
- `"cbbd"` → `"bb"`

---

## 思路 1：中心扩展（面试首选）

关键结论：回文串从中心往两边对称。中心不是 n 个，而是 **2n-1 个**。

- 奇数长度回文 → 中心是**一个字符**（`l == r`）
- 偶数长度回文 → 中心是**字符之间的一条缝**（`r == l + 1`）

统一写法：`c` 遍历 `0 .. 2n-2`

```cpp
int l = c / 2;
int r = l + (c % 2);   // c 偶 -> l==r（字符中心）；c 奇 -> l+1==r（缝隙中心）
```

从 `(l, r)` 出发，只要 `l >= 0 && r < n && s[l] == s[r]` 就 `--l; ++r;`，出界或不等即停。

**退出时 `l`、`r` 各自多走了一步**，所以答案区间是 `[l+1, r-1]`，长度是 `r - l - 1`（不是 `r-l+1`）。

```cpp
std::string longestPalindrome(const std::string& s) {
    const int n = static_cast<int>(s.size());
    if (n < 2) return s;                       // "" 和 "a" 直接返回

    int bestLen = 1, bestStart = 0;
    for (int c = 0; c < 2 * n - 1; ++c) {
        int l = c / 2;
        int r = l + (c % 2);
        while (l >= 0 && r < n && s[l] == s[r]) { --l; ++r; }
        const int len = r - l - 1;             // [l+1, r-1] 才是回文
        if (len > bestLen) { bestLen = len; bestStart = l + 1; }
    }
    return s.substr(bestStart, bestLen);
}
```

> 不熟练时可以写两段式（奇数中心 `l=r=i`、偶数中心 `l=i, r=i+1`），逻辑更直白，但代码翻倍。

---

## 思路 2：动态规划（会讲即可）

- 状态：`dp[i][j]` 表示 `s[i..j]` 是否为回文
- 转移：`dp[i][j] = (s[i] == s[j]) && (j - i == 1 || dp[i + 1][j - 1])`
  - `j - i == 1` 是长度 2 的特判：此时 `s[i+1..j-1]` 是空串
  - **不能写成 `s[i] == s[j] && s[i+1] == s[j-1]`**：长度 ≥ 6 会误判（`"abxyba"` 满足两端两层相等却不是回文）
- 边界：`dp[i][i] = true`（长度 1 一定是回文）
- **遍历顺序**：`dp[i][j]` 依赖 `dp[i+1][j-1]`（更短、更靠内），所以
  - `i` 从 `n-1` 递减、`j` 从 `i+1` 递增 ✅
  - 或按子串长度 `len` 从 1 递增 ✅
  - 若 `i` 从 0 递增 → 读到的 `dp[i+1][j-1]` 还是初始化的 0，答案全错
- 边填表边更新 `bestLen` / `bestStart`，最后 `return s.substr(bestStart, bestLen)`（题目要子串，不是长度）

```cpp
std::string longestPalindromeDP(const std::string& s) {
    const int n = static_cast<int>(s.size());
    if (n < 2) return s;

    std::vector<std::vector<char>> dp(n, std::vector<char>(n, 0));
    int bestLen = 1, bestStart = 0;

    for (int i = n - 1; i >= 0; --i) {
        dp[i][i] = 1;
        for (int j = i + 1; j < n; ++j) {
            if (s[i] == s[j] && (j - i == 1 || dp[i + 1][j - 1])) {
                dp[i][j] = 1;
                if (j - i + 1 > bestLen) { bestLen = j - i + 1; bestStart = i; }
            }
        }
    }
    return s.substr(bestStart, bestLen);
}
```

---

## 复杂度对比

| 写法 | 时间 | 空间 | 说明 |
|---|---|---|---|
| 中心扩展 | O(n²) | **O(1)** | 2n-1 个中心，每个最多扩 n 步；无需额外内存，推荐 |
| 动态规划 | O(n²) | O(n²) | 状态数 n²，每格 O(1)；可用滚动数组压到 O(n)，但可读性差 |
| Manacher | O(n) | O(n) | 只做了解，面试不要求手写 |

**最坏情况**：`s = "aaaa"`（全相同字符），每个中心都能一路扩到边界，总扩展次数 ~n²/4，中心扩展退化为 O(n²)——这正是它的复杂度上界而不是均摊。

---

## 易错点（自己踩过的）

1. **off-by-one**：`while` 退出时 `l`/`r` 已越界，回文区间是 `[l+1, r-1]`、长度 `r - l - 1`；写成 `[l, r]` 会多带两个不匹配字符。
2. **DP 转移写成 `s[i+1] == s[j-1]`**：只比较了去掉两端后的那两个字符，没保证中间整段是回文 → 必须用 `dp[i+1][j-1]`。
3. **DP 遍历方向**：`i` 必须递减（或按 len 递增），否则读到未计算的 0。
4. **长度 2 漏特判**：`dp[i+1][j-1] = dp[i+1][i]` 是下三角无效格（恒 0），不特判所有偶数长度回文都被漏掉。
5. **空串 / 单字符**：`n < 2` 直接 `return s`，否则 `bestLen=1` 配合空串会越界。
6. **返回类型**：题目要子串，不是长度；`bestStart` 与 `bestLen` 要一起维护。

---

## 面试话术

> 这题我用中心扩展：回文串必然关于中心对称，中心有 2n-1 个（n 个字符 + n-1 条缝），对每个中心向两边扩，O(n) 个中心 × 最多 O(n) 扩展 = O(n²) 时间、O(1) 空间。
> DP 也能做，`dp[i][j]` 表示 s[i..j] 是否回文，转移依赖 `dp[i+1][j-1]` 所以 i 要逆序遍历；但要 O(n²) 空间、代码更长，工程上不优先。
> 还有 O(n) 的 Manacher 算法，不过不要求现场手写。

---

## 关联

- 相关：LC647 回文子串（中心扩展每成功扩一步就计数 +1）、LC125 验证回文串、LC516 最长回文子序列
- 代码：`labs/w02-lc5/lc5.cpp`（中心扩展 + DP 双版本，含测试用例）
