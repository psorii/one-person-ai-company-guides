
# Agent 为什么一直犯同样的错

你周二纠正过它。周四它又做了一次。没有东西坏掉：纠正活在一个已经结束的聊天里。

agent 的记忆不是打开某个功能，而是一个你写下来的档案。

## 一次纠正的五个栏位

```
日期：2026-11-12
触发：在 /pricing 改价，却没检查 checkout.json
规则：改价前必须同步 checkout.json 并重跑 build
范围：任何碰到定价的 session
拥有者：开发＋写手
```

五行。下一个 session 读一次，就不会再犯。

## 放在哪

`memory/decisions.md`，并在 `CLAUDE.md` 里引用：

```
开工前：先读 memory/decisions.md。里面的规则优先于习惯。
```

根目录那一行，才是让记忆成真的东西。没有它，那个档案只是没人看的日记。

## 让规则站得住的条件

- **先写触发点。**「改价时…」会触发；「小心一点」不会。
- **范围窄。**「任何碰定价的 session」可执行；「所有人、永远」会被忽略。
- **有拥有者。** 没有主人的规则，下次清理就被删。
- **留日期。** 旧规则可以依证据退场，不是凭感觉。

## 每週五分钟

- 这週哪些规则被触发？留着。
- 哪些超过一个月没触发？退场或收窄。
- 哪些被违反？规则太模糊——改写成有触发点的版本。

整个维护循环就这些，比重复解释同一次纠正省时间。

## 这不是什么

不是微调、不是向量库、不是「context engineering」。就是一个 markdown 档，每条规则五个栏位，每个 session 开头读一次。

## 为什么大家跳过，然后付代价

跳过在一周内感觉比较快。然后同样三个错在不同 session 回来，每次都吃掉一个审查循环。写档案每次纠正五分钟，换掉重复发生。

## 这套东西在哪

模板包内含 `memory/` 与决策格式，以及让 session 真的去读的那一行 `CLAUDE.md`。想知道你现在的档案能不能拦住任何一条规则，先[免费测分](https://xynex.sekai.center/zh/check)。

## 常见问题

### 几条规则之后档案会太大？
大约三十条。超过就按领域分组（定价、发布、部署），每组控制在一屏内。

### 每次纠正都要变成规则吗？
不用。一次性的修法留在 brief。规则是给会重复发生的事。

### 模板包多少钱？
创始价每月 $19.99，或每年 $79。详见[价格页](https://xynex.sekai.center/pricing)。

```json-ld
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "几条规则之后档案会太大？", "acceptedAnswer": {"@type": "Answer", "text": "大约三十条。超过就按领域分组，每组控制在一屏内。"}},
    {"@type": "Question", "name": "每次纠正都要变成规则吗？", "acceptedAnswer": {"@type": "Answer", "text": "不用。一次性的修法留在 brief。规则是给会重复发生的事。"}},
    {"@type": "Question", "name": "模板包多少钱？", "acceptedAnswer": {"@type": "Answer", "text": "创始价每月 19.99 美元，或每年 79 美元。详情：https://xynex.sekai.center/pricing"}}
  ]
}
```
