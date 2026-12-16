# plain-talk-docs

> 把技术文档、机翻腔和官腔书面语，讲成一个人坐在你旁边说话的样子。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skill](https://img.shields.io/badge/type-Agent%20Skill-blue)](#安装)
[![Language](https://img.shields.io/badge/lang-中文-red)](README.md)

一个只做一件事的 Agent Skill：输入看不懂的官方文档，输出不用回读就能顺着读下去的口语讲解。

## 它解决什么问题

官方文档和机翻内容有个通病，语法没错，信息也全，但读起来像在念给空气听。"在检测到可重试错误时，客户端应当采用带抖动的指数退避策略进行重试"，这句话每个字都认识，合起来你不知道自己该干什么。

大多数"解释一下"的工具会做两件事之一：把原文改写成更漂亮的标题加列表，或者把原文缩短。前者只是换了排版，后者直接丢信息。这个 skill 要求的是第三种：结构打散，信息一个不丢，用一个人的口吻重新讲一遍。

## 效果长什么样

原文：

> 如果已知道上下文中的目标类型，则可以从 `new` 表达式中省略类型名称。

输出：

> 左边已经写明这个变量是什么类型了，右边 `new` 后面就不用再重复写一遍类型名字，类型名字很长的时候这么写能省不少事。……坑就在这儿：周围要是没给它足够的信息，它就没法猜，直接编译报错。最容易踩的是 `var` 配空 `new`。

段落是连贯的，没有小标题，没有项目符号，术语出现之前先把意思说清楚。完整对照见 [examples/](examples/)。

## 安装

Skill 就是一个目录里放一份 `SKILL.md`。把它放到你所使用客户端的 skills 目录下即可。

Claude Code：

```bash
git clone https://github.com/Zengweixue/plain-talk-docs.git ~/.claude/skills/plain-talk-docs
```

Trae / 其他兼容 SKILL.md 的客户端：

```bash
git clone https://github.com/Zengweixue/plain-talk-docs.git ~/.trae-cn/skills/plain-talk-docs
```

不想用克隆，直接把仓库里的 `SKILL.md` 复制到对应目录也可以，技能本体只有这一个文件。

## 用法

装好之后不用记命令，说人话就行。触发它的说法包括：

- "这段文档看不懂，给我讲讲"
- "说人话"
- "大白话讲讲这个"
- "别打官腔"
- "不要分点，像聊天一样给我讲一遍"

也可以直接把文档贴进来，补一句"用 plain-talk-docs 讲"。

## 规则一览

完整规则在 [SKILL.md](SKILL.md)，核心就三条。

输出形式上，只允许连贯段落，标题、编号、列表、表格、引用块一律不许出现，"首先其次最后"这种分点腔也禁掉，改用"然后""还有""说到这个"来衔接。

说话风格上，短句为主，一句只说一件事，允许打比方，术语必须先解释意思再亮名字，书面句式和英文直译句式全部拆掉。

内容处理上，原文有多少知识点就得讲多少，风险、警告、易错点必须保留并且讲明白，数字、范围、符号这类事实信息原样照抄。原文自己写错或翻译错误的地方，要指出来而不是将错就错。

## 示例

| 领域 | 原文类型 | 对照 |
| --- | --- | --- |
| 编程语言 | C# 语言规范，机翻腔 | [01-csharp-target-typed-new.md](examples/01-csharp-target-typed-new.md) |
| 云服务 | API 重试策略，官腔 | [02-cloud-api-retry.md](examples/02-cloud-api-retry.md) |
| 前端框架 | React 文档，直译句式 | [03-react-effect-cleanup.md](examples/03-react-effect-cleanup.md) |
| 法律文书 | 用户协议条款 | [04-terms-of-service.md](examples/04-terms-of-service.md) |

每个示例都包含原文、人话版，以及一句"这版做了什么"，方便看清改写时到底动了哪里。

## 不适用的情况

需要精确字面量的场景不要用它，比如 API 签名字段、正则、加密参数、必须逐字引用的合同条款原文。它做的是讲解，不是改写付费交付物。另外，它的产出是给人读的，不适合直接当文档正文发布。

## 项目结构

```
plain-talk-docs/
├── SKILL.md          # 技能本体，规则与触发条件都在这里
├── examples/         # 改前改后的完整对照
├── README.md
├── LICENSE
└── CHANGELOG.md
```

## 参与贡献

欢迎提 Issue 补充"官话反例"，这是这个项目最有价值的输入。如果你遇到一段怎么读都读不懂的官方表述，贴进来，并附上你认为的人话版，我会把它收进 [examples/](examples/)。

改规则前请先看 [SKILL.md](SKILL.md) 的硬规则部分。这个 skill 的价值来自克制，规则越少越硬，效果越稳定，所以不打算加入"可选格式""按需输出列表"这类开关。

## License

[MIT](LICENSE)
