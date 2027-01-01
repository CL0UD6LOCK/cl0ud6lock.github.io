---
title: "用 abba 看懂滑动窗口的左边界"
date: 2027-01-01T09:20:00+08:00
tags: [算法, "C++"]
summary: "最后一个 a 出现时，左边界应该留在下标 2。手推四个字符，就能看出为什么这里需要 max。"
---

求最长无重复子串时，可以用一张表记住每个字符上次出现的位置。看到重复字符，就把左边界移到旧位置的下一格。这个说法漏了一个条件。

| 下标 | 字符 | 左边界 | 当前窗口 |
| --- | --- | --- | --- |
| 0 | a | 0 | a |
| 1 | b | 0 | ab |
| 2 | b | 2 | b |
| 3 | a | 2 | ba |

走到最后一行，上一个 `a` 在下标 0，早就离开窗口了。如果把左边界改成 1，窗口就变成了 `bba`，两个重复的 `b` 又回来了。

所以左边界只能向右移动，或者留在原地。

```cpp
int longest(const std::string& s) {
    std::unordered_map<char, int> last;
    int left = 0, best = 0;
    for (int right = 0; right < (int)s.size(); ++right) {
        char c = s[right];
        if (last.count(c))
            left = std::max(left, last[c] + 1);
        last[c] = right;
        best = std::max(best, right - left + 1);
    }
    return best;
}
```

这里按字节处理字符串，适用于 ASCII 输入。用 `abba` 跑一遍，最长长度是 2。
