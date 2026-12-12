
# 怎么写出 AI 智能体真的能执行的 brief

prompt 是在要一段输出，brief 是在派一件工作。差别是七个栏位，也是「要重做一次的回覆」与「可以直接出的档案」之间的差别。

## 七个栏位

1. **结果** —— 一句话，之后世界上多出来的那个东西。
2. **路径** —— 这份工作可以碰的确切档案或资料夹，其他都不在范围内。
3. **完成定义** —— 档案＋检查＋下一步，写在 brief 里，不是暗示。
4. **检查** —— 能证明它的指令：`npm test`、`curl -I`、两种宽度的截图。
5. **限制** —— 不能改的东西：价格、金钥、别的资料夹、语气、依赖。
6. **关卡** —— 哪些动作要先得到你的点头。
7. **交接** —— 下一个 session 需要知道的三行。

## 填好的例子

```
结果：价格页显示 $19.99/月与 $79/年，所有购买键可用。
路径：public/pricing.html、public/zh/pricing.html、checkout.json
完成：档案已改＋selftest 通过＋390px 截图＋状态笔记
检查：node tools/selftest.mjs（预期 55/55）
限制：价格行以外的文案不动；不碰 /order
关卡：无（不发布、不部署）
交接：done / open / next，写到 STATUS/pricing.md
```

写它 90 秒，省掉一小时审查。

## brief 不是什么

- **不是愿望清单。** 一份 brief 三个结果，会得到一个结果加两个理由。
- **不是教学文件。** agent 得先学领域，那是另一份调研 brief。
- **不是聊天开场。**「我们先探索一下」换来的是摘要，不是工作。

## 最常被跳过的两个栏位

**检查。** 没有它，「完成」是一种意见；有它，分歧变成一条失败的指令。

**限制。** 没有它，为达成结果最优化的 agent 会改掉挡路的一切——包括你还在草拟的价格档。

## 四步写完

1. 一句话说结果，有数字就写数字。
2. 列出路径。列不出来，代表任务还没准备好。
3. 把 repo 里的检查指令贴进去。
4. 加上三行交接要求。

然后送出，只读状态笔记。

## 为什么这样能扩展

五份 brief 的五个 session 像一个小团队；五个 prompt 的五个 session 像五个人在猜。brief 是便宜的那一段，重工是贵的那一段。

模板包附这七个栏位的 brief 范本，加上 `ops/` 关卡决定什么可以离开资料夹。看[价格页](https://xynex.sekai.center/zh/pricing)——每月 $19.99 或每年 $79。

## 常见问题

### brief 该多长？
200 字以内。超过就拆任务。

### 可以重复用同一份 brief 吗？
可以当范本——但每次都要重看路径与检查指令。

### 模板包多少钱？
每月 $19.99，或每年 $79。详见[价格页](https://xynex.sekai.center/pricing)。

```json-ld
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "brief 该多长？", "acceptedAnswer": {"@type": "Answer", "text": "200 字以内。超过就拆任务。"}},
    {"@type": "Question", "name": "可以重复用同一份 brief 吗？", "acceptedAnswer": {"@type": "Answer", "text": "可以当范本——但每次都要重看路径与检查指令。"}},
    {"@type": "Question", "name": "模板包多少钱？", "acceptedAnswer": {"@type": "Answer", "text": "每月 19.99 美元，或每年 79 美元。详情：https://xynex.sekai.center/pricing"}}
  ]
}
```
