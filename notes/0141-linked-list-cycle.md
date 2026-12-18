# 0141. 环形链表（简单 · 链表 · 快慢指针）

## 思路
- Floyd 判圈：slow 每次 1 步，fast 每次 2 步
- 有环：fast 先入环，slow 入环后每轮追近 1 步，最终相遇（fast == slow）
- 无环：fast 走到 nullptr 或 fast->next == nullptr，返回 false

## 边界
- head == nullptr → false
- 单节点 / 尾节点 next 为空 → 循环不进入，false
- while 条件必须 `fast != nullptr && fast->next != nullptr`
- 先移动再比较 `slow == fast`（循环前比较会因初始 head == head 误判）
- 环长 1 的自环 → 第一轮即相遇，true

## 复杂度
- 时间 O(n)：无环 fast 走 n/2 步；有环 slow 入环后至多环长步相遇
- 空间 O(1)：只用两个指针

## 坑
- `fast->next->next` 前必须保证 `fast && fast->next`
- 不是“快指针指向慢指针”，是 `fast == slow`
- 哈希表解法 O(n) 空间，能过但非最优

