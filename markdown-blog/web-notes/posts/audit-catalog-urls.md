---
title: 用 JavaScript 找出资料目录中重复的链接
author: Jake Tao
date: '2026-12-02'
summary: 使用 URL 和 Map 找出需要人工检查的重复链接，同时保留不同版本的候选资料。
---

资料收集得越多，越容易把同一个地址记两次；但两条标题相同的资料，也可能对应不同版本，不能直接删除。我维护的 [资料星球](https://resources.packscena.com/) 是一个按主题整理中文学习资料的目录。这篇文章用独立构造的示例说明一种检查方法，示例数据并非生产目录导出。

目标是找出**值得人工复核的候选**：用 URL 生成比较键，相同键放到一组；保留原始记录，不自动删除。示例只做本地计算，不访问网站，也不读取网盘文件。

## 先区分标题与地址

假设两条记录叫“Python 入门”，地址分别是 `/python` 和 `/python?version=2`。两者标题一样，但查询参数可能表示不同版本，所以先保留两条。相反，域名大小写或 HTTPS 默认端口不同，`URL` 解析后的地址可能一致，这时可以列为候选。

下面的样例保留查询参数和 `#` 片段，不擅自删除；片段有时是页内锚点，有时也可能承载单页应用的路由。即使两个规范化地址一致，也只能说明它们的地址键相同，不能证明文件内容、授权或当前可用状态相同。

## 可运行示例

保存为 `audit.mjs`，使用 Node.js 运行：`node audit.mjs`。示例在 Node.js 22.19.0 上运行并通过内置断言。

```javascript
import assert from 'node:assert/strict';

function audit(records) {
  const groups = new Map();
  const invalid = [];
  for (const { id, title, url } of records) {
    let key;
    try {
      const parsed = new URL(url);
      if (!['http:', 'https:'].includes(parsed.protocol)) throw new Error('unsupported scheme');
      key = parsed.href;
    } catch {
      invalid.push(id);
      continue;
    }
    const group = groups.get(key) ?? [];
    group.push({ id, title });
    groups.set(key, group);
  }
  return {
    candidates: [...groups.entries()]
      .filter(([, group]) => group.length > 1)
      .map(([url, group]) => ({ url, ids: group.map(item => item.id) })),
    invalid,
  };
}

const sample = [
  { id: 'A1', title: 'Python 入门', url: 'https://EXAMPLE.com:443/python' },
  { id: 'A2', title: '入门资料副本', url: 'https://example.com/python' },
  { id: 'B1', title: 'Python 入门', url: 'https://example.com/python?version=2' },
  { id: 'C1', title: '待补地址', url: 'not-a-url' },
];
const result = audit(sample);
assert.deepEqual(result.candidates, [{ url: 'https://example.com/python', ids: ['A1', 'A2'] }]);
assert.deepEqual(result.invalid, ['C1']);
console.log(JSON.stringify(result, null, 2));
```

输出：

```json
{
  "candidates": [
    { "url": "https://example.com/python", "ids": ["A1", "A2"] }
  ],
  "invalid": ["C1"]
}
```

`A1` 和 `A2` 的域名大小写及默认端口经 URL 解析后得到相同地址，因此进入同一候选组。`B1` 的参数不同，虽然标题与 `A1` 相同，仍不会被合并。`C1` 不是有效绝对网址，被列入待修复记录。

## 接到真实目录时

1. 保留每条资料的原始 ID、原始地址、来源和最后检查时间，把候选组作为待审核清单。
2. 分别核对版本、发布方和访问方式，再决定保留、合并或只建立关联。失败或需要登录的地址应标记为“未核实”，不能仅凭 HTTP 状态判断资料已失效。
3. 分享地址可能包含提取码或访问令牌。上线日志和公开报告不要输出完整敏感查询参数；本文的 `example.com` 地址均为虚构示例。

这个检查只处理地址格式与重复候选：它不会下载资料、验证文件内容、自动确认版权，也不会判断搜索引擎是否收录。大目录可以分批执行，但每批的原始记录和审核决定都应保留。

*作者维护资料星球；本文由 AI 协助起草，示例代码与输出经过本地运行核对。*
