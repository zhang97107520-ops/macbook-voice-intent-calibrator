# MacBook Voice Intent Calibrator

A privacy-safe Codex skill for handling messy MacBook voice dictation.

一个用于处理 MacBook 语音输入识别错误的 Codex Skill，已做脱敏处理，适合公开或私有仓库保存。

## What It Solves

Voice dictation often produces messages with wrong homophones, missing punctuation,
repeated fragments, mixed Chinese and English, or unclear intent. This skill tells
the assistant to infer the likely meaning first, state the assumption briefly, and
continue working instead of forcing the user to rewrite the prompt.

语音输入经常会出现同音错字、标点丢失、重复片段、中英混杂、意图不完整等问题。
这个 skill 的目标是让助手先校准意图，再继续执行，而不是要求用户把口语化内容重新写成正式 prompt。

## How It Responds

Chinese pattern:

```text
我先按这个意思理解：...
当前真正要处理的是：...
```

English pattern:

```text
I will interpret this as: ...
The actual task is: ...
```

## Safety Rule

The assistant should ask for confirmation only when ambiguity affects money,
deployment, cloud permissions, privacy, safety, legal risk, scheduling, deletion,
or irreversible file changes.

当歧义涉及付款、部署、云权限、隐私、安全、法律、工期、删除或不可逆改动时，助手才需要简短确认。

## Privacy

This repository intentionally avoids personal names, customer details, addresses,
account identifiers, private project names, and business-specific examples.

本仓库刻意去掉了个人姓名、客户信息、地址、账号标识、私有项目名和具体业务案例。

## Files

- `SKILL.md`: the actual Codex skill.
- `agents/openai.yaml`: optional interface metadata for skill lists.

## Suggested Use

Use this skill when a user says they are using MacBook voice input, F5 dictation,
or when the message looks like rough speech rather than a polished written prompt.

当用户提到 MacBook 语音输入、F5 输入，或消息明显是口语化碎片时，可以启用这个 skill。
