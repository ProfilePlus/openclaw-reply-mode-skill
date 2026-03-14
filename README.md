# openclaw-reply-mode-skill

[OpenClaw](https://github.com/openclaw/openclaw) 的回复格式控制 skill，让 AI 根据用户指令动态切换语音/文字回复模式。

## 背景

在使用 OpenClaw 同时接入 QQ 和飞书渠道时，默认行为是：

- QQ 发语音 → AI 转录后用**文字**回复
- 飞书发语音 → AI 用**文字**回复（即使配置了 `voiceDelivery: voice`）

缺少一套统一的、用户可以主动控制的回复格式切换机制。

本 skill 解决以下问题：

1. **默认镜像**：语音进 → 语音回，文字进 → 文字回
2. **持久切换**：用户说「语音模式」后，AI 始终用语音回复，直到取消
3. **次数限定**：「接下来3条用语音」，计数耗尽后自动恢复
4. **单条覆盖**：「这次用文字」，仅影响当前消息，不消耗持久计数
5. **自动降级**：语音合成失败时静默降级为文字，不报错

## 支持渠道

| 渠道 | 语音回复方式 | 依赖 |
|------|------------|------|
| QQ (qqbot) | `<qqvoice>` 标签 | qqbot 插件 + TTS + ffmpeg |
| 飞书 | 系统层 voiceDelivery 自动处理 | feishu 插件 + TTS |

## 安装

将 `SKILL.md` 放入 OpenClaw 的 skills 目录：

```bash
mkdir -p ~/.openclaw/skills/reply-mode
cp SKILL.md ~/.openclaw/skills/reply-mode/SKILL.md
```

重启 gateway 后执行：

```bash
openclaw skills list
# 应看到 ✓ ready  🎙️ reply-mode
```

## 配套配置

### QQ 渠道（openclaw.json）

```json
{
  "channels": {
    "qqbot": {
      "tts": {
        "provider": "local_audio",
        "model": "edge-tts",
        "voice": "zh-CN-XiaoxiaoNeural"
      }
    }
  }
}
```

### SOUL.md（AI 行为规则）

同步配置 `~/.openclaw/SOUL.md`，内容见 [SOUL.md](./SOUL.md)。

SOUL.md 定义了 AI 的决策优先级：

```
单条覆盖 > 持久覆盖 > 默认（镜像输入格式） > 渠道能力降级
```

## 用户指令示例

| 用户说 | 效果 |
|--------|------|
| 「语音模式」 | 始终语音回复，直到取消 |
| 「文字模式」 | 始终文字回复，直到取消 |
| 「接下来3条用语音」 | 语音回复3次后自动恢复 |
| 「这次用文字回复」 | 仅本条消息用文字 |
| 「恢复默认」 | 清除所有设置，恢复自动镜像 |

## 依赖

- OpenClaw >= 2026.3.2
- qqbot 插件（QQ 渠道）：`@sliverp/qqbot`
- ffmpeg（QQ 语音格式转换 SILK）
- local_audio / edge-tts（TTS 引擎）
