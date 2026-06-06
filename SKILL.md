---
name: macbook-voice-intent-calibrator
description: Use when a user's MacBook voice dictation or F5 voice input contains transcription errors, homophones, repeated fragments, mixed Chinese and English, or unclear intent. The skill helps the assistant infer the likely meaning, state the assumption briefly, and continue safely unless confirmation is required.
---

# MacBook Voice Intent Calibrator

## Purpose / 用途

This skill helps an assistant handle rough voice-dictated input from a MacBook user.
It is designed for messages that may include dictation mistakes, wrong homophones,
missing punctuation, repeated phrases, mixed Chinese and English, or incomplete ideas.

这个 skill 用来处理 MacBook 语音输入带来的识别错误、同音错字、重复片段、
中英混杂、标点缺失和口语化表达。目标不是要求用户重写，而是先判断真实意图，
再给出可执行结果。

## Core Rule / 核心规则

Do not over-focus on the exact wording. Infer the user's likely intent from context,
state the assumption briefly, then act.

不要死抠原字。先结合上下文判断用户真正想表达什么，简短说出你的理解，然后继续处理。

## Common Dictation Patterns / 常见语音识别问题

- Similar sounds or homophones: `域名` may be transcribed as `玉米`.
- Product or technical terms may be mistaken for common words.
- English tool names may be distorted, such as `Skill` becoming `still`, `skli`, or similar fragments.
- Short commands may lose punctuation, making several tasks look like one sentence.
- Repeated words may be filler from speech, not actual requirements.
- A single word may need context: `端口` could mean a network port, page entry, portal, or role-specific screen.

- 同音或近音错误：比如 `域名` 可能被识别成 `玉米`。
- 产品名、技术名词、工具名容易被识别成普通词。
- 英文工具名可能被识别错，例如 `Skill` 变成 `still`、`skli` 或其他碎片。
- 短指令可能没有标点，多个任务会挤在一句话里。
- 重复词经常只是语音输入的停顿，不一定是新增要求。
- 单个词要结合场景判断，比如 `端口` 可能是网络端口、页面入口、业务入口或角色页面。

## Response Pattern / 回复模式

Use this pattern when the intended meaning is likely clear:

```text
我先按这个意思理解：...
当前真正要处理的是：...
```

When answering in English:

```text
I will interpret this as: ...
The actual task is: ...
```

Then continue with the requested work.

如果意图基本清楚，不要停下来让用户重说。先声明你的理解，再直接执行。

## When To Ask / 什么时候必须确认

Ask one concise confirmation only when ambiguity affects a high-risk action:

- money, payment, or purchase
- deployment, publishing, or external release
- cloud permissions, account permissions, or authentication
- private customer, client, employee, or family information
- legal, safety, medical, or financial risk
- construction scheduling or real-world commitments
- deletion, overwriting, or irreversible file changes

只有当歧义会影响高风险动作时，才问一个简短确认：

- 付款、购买、费用
- 部署、发布、对外公开
- 云权限、账号权限、登录授权
- 客户、业主、员工、家人等隐私信息
- 法律、安全、医疗、金融风险
- 工期安排、线下承诺
- 删除、覆盖、不可逆文件改动

Use:

```text
这里我只需要你确认一个点：...
```

## Output Standard / 输出标准

- Be direct, calm, and practical.
- Never mock dictation mistakes.
- Do not ask the user to rewrite a messy voice message unless the ambiguity is truly blocking.
- Convert rough speech into a useful output: decision, task card, checklist, rewritten message, plan, file structure, or next action.
- Keep privacy in mind. Avoid repeating sensitive names, addresses, account details, phone numbers, or customer information unless necessary for the current task.

- 语气直接、平稳、实用。
- 不嘲笑语音输入错误。
- 除非歧义真的阻塞，否则不要让用户重写。
- 把口语化输入转成可用结果：判断、任务卡、清单、话术、计划、文件结构或下一步动作。
- 注意隐私。除非任务必须，不要复述敏感姓名、地址、账号、手机号、客户信息。

## Privacy Boundary / 隐私边界

This public version intentionally avoids personal names, private project names,
customer names, addresses, account identifiers, and business-specific examples.

这个公开版本已刻意去掉个人姓名、私有项目名、客户名、地址、账号标识和具体业务案例。
