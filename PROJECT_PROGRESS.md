# HRI Companion Demo 项目进度

更新时间：2026-05-29

## 当前定位

本项目是一个具身陪伴机器人 demo，目标不是做普通聊天框，而是验证：

```text
摄像头/麦克风感知 + VLM 场景理解 + 身份识别 + 关系记忆 + 主动策略
```

能否形成一个“长期在场、理解人和环境、知道什么时候该说话”的关系型智能体。

## 已实现模块

### 1. 投资人演示前端

- 中心视频舞台布局。
- 左右围绕身份、关系记忆、VLM 场景理解、场景记忆图、主动策略等面板。
- 页面视觉已从工程仪表盘调整为 investor demo 叙事结构。

### 2. 摄像头和麦克风

- 支持完整感知启动。
- 支持“只测试摄像头”，用于排查权限问题。
- 摄像头状态、错误原因会在 UI 上显示。

### 3. MediaPipe 人脸追踪

- 本地 vendored MediaPipe JS/WASM/model。
- FaceLandmarker 输出 bbox、landmarks、blendshapes。
- UI 显示 Face HUD 和实时人脸字段。

### 4. 互动状态推断

当前不做医学情绪诊断，而是输出：

- readiness
- arousal
- energy
- quiet need
- interaction state

状态用于判断机器人是否应该主动介入。

### 5. VLM 场景理解

- 每 3 秒抽 1 帧。
- 累计 3 帧后约 9-10 秒送一次 VLM。
- 使用 SenseAudio-compatible `messages` 接口。
- 图片格式使用 Anthropic 风格 base64 image part。
- 输出结构化场景 JSON：活动、物体、交互、动作变化、打断时机、建议动作。

### 6. 持续场景记忆

当前已有基础 scene memory：

- objects
- relations
- events
- object/relation/event counters

但目前仍偏 label-level，后续重点是升级为 instance-level relationship memory。

### 7. 身份和关系档案

当前有三路身份信号：

- 显式身份选择
- 人脸识别路线：InsightFace / ArcFace
- 声纹识别路线：SpeechBrain ECAPA

真实身份识别接口已建立，但仍需继续稳定模型运行和采样质量。

### 8. LLM 陪伴对话

- `/api/chat` 接入 SenseAudio-compatible messages API。
- 前端支持文本输入、ASR、TTS。
- 对话上下文包含人物、记忆、场景、状态、关系等信息。

## 当前主要风险

1. 真实人脸识别仍需稳定 face crop 和 InsightFace runtime。
2. 真实声纹识别依赖 SpeechBrain 模型下载和音频采样质量。
3. scene memory 当前还不是实例级 object re-id。
4. 前端关系图谱还需要产品化显化。
5. 隐私控制和记忆删除功能需要补齐。

## 重点下一步

当前最适合实习生推进的任务是：

```text
实例级关系图谱显化
```

具体任务见：

```text
TASK_GUIDE.md
```

项目交接说明见：

```text
HANDOVER_README.md
```

## 运行方式

```bash
cd /Users/xiaoxiaobo/Documents/HRI
LLM_PROVIDER=openai-compatible \
LLM_BASE_URL=https://api.senseaudio.cn/v1 \
LLM_MODEL=senseaudio-s2 \
LLM_WIRE_API=messages \
LLM_MAX_TOKENS=16384 \
LLM_TIMEOUT_MS=600000 \
MAX_REQUEST_BYTES=12582912 \
FACE_MODEL_NAME=buffalo_s \
IDENTITY_TIMEOUT_MS=180000 \
node server.mjs
```

打开：

```text
http://localhost:8173/
```
