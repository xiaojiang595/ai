# 肉包架构速览

> 这是一个快速参考文档。完整详细的分析请查看 [实现原理分析](./IMPLEMENTATION_ANALYSIS.md)。

## 核心架构（自下而上）

```
┌─────────────────────────────────────┐
│   UI 层 (Jetpack Compose)           │  用户交互界面
├─────────────────────────────────────┤
│   Skills 层 (意图识别)              │  智能任务分发
├─────────────────────────────────────┤
│   Tools 层 (原子能力)               │  基础操作封装
├─────────────────────────────────────┤
│   Agent 层 (AI 决策)                │  智能规划执行
├─────────────────────────────────────┤
│   VLM Client (视觉理解)             │  多模态 AI
├─────────────────────────────────────┤
│   Controller (设备控制)             │  系统级操作
├─────────────────────────────────────┤
│   Shizuku (权限框架)                │  ADB 权限
└─────────────────────────────────────┘
```

---

## 工作流程

### 标准流程

```
用户输入 "帮我点个汉堡"
    ↓
1. Skills 层：意图匹配
    ├─ 高置信度 Delegation → DeepLink 打开小美 AI → 完成 ✅
    └─ 低置信度/无匹配 → 进入标准 Agent 循环
    ↓
2. Agent 循环 (最多 25 步)
    ├─ 截屏 (Shizuku screencap)
    ├─ Manager: 制定计划 (VLM 分析)
    ├─ Executor: 决定动作 (VLM 分析)
    ├─ 执行: tap/swipe/type (Shizuku input)
    ├─ Reflector: 评估效果 (VLM 分析)
    └─ 循环 or 完成
```

---

## 核心组件速查

### Agent 层 - 四个专业 Agent

| Agent | 职责 | 输入 | 输出 |
|-------|------|------|------|
| **Manager** | 任务规划 | 用户指令 + 屏幕 | 高层次计划 |
| **Executor** | 动作决策 | 计划 + 屏幕 | 具体动作 |
| **Reflector** | 效果评估 | 动作 + 屏幕 | 成功度 (A/B/C) |
| **Notetaker** | 经验总结 | 历史记录 | 避坑建议 |

### Skills 层 - 两种执行模式

| 模式 | 类型 | 适用场景 | 示例 |
|------|------|----------|------|
| **Delegation** | 快速路径 | 有 AI 能力的 App | 用小美点外卖 |
| **GUI 自动化** | 标准路径 | 普通 App | 在美团上操作 |

### Tools 层 - 六大基础工具

| Tool | 功能 | 示例 |
|------|------|------|
| `search_apps` | 智能搜索应用 | "weixin" → 微信 |
| `open_app` | 打开应用 | 打开"微信" |
| `deep_link` | DeepLink 跳转 | beam://www.meituan.com |
| `clipboard` | 剪贴板操作 | 复制/粘贴文本 |
| `shell` | Shell 命令 | input tap 500 800 |
| `http` | HTTP 请求 | GET/POST API |

---

## 关键技术点

### 1. 为什么不需要电脑？

**Shizuku 的魔法**
```
传统方案:
手机 ←USB→ 电脑 (Python + ADB)

肉包方案:
手机 App → Shizuku UserService (ADB 权限) → 系统命令
```

只需启动一次 Shizuku，之后完全脱离电脑。

### 2. 原生 vs Python

| 对比项 | Python (MobileAgent) | Kotlin (肉包) |
|--------|---------------------|--------------|
| 截屏 | adb pull 到电脑 | App 内直接获取 |
| 分析 | 电脑上调用 API | App 内调用 API |
| 操作 | adb shell 执行 | Shizuku 执行 |
| 延迟 | 高（网络传输） | 低（本地处理） |
| 用户体验 | 需要电脑和数据线 | 一个 App |

### 3. Skills 层创新

**传统方案：** 每次都从头 GUI 自动化，慢且易错

**肉包方案：**
- **能委托就委托** - 直接打开小美/豆包等 AI App
- **不能委托再操作** - 有步骤指导的 GUI 自动化

**效率提升：** 快速路径 1 步完成，传统方案可能需要 10+ 步

### 4. 多 Agent 优势

**单 Agent 问题：**
- Prompt 太长 (5000+ tokens)
- 职责混乱
- 难以优化

**多 Agent 优势：**
- 每个 Agent 的 Prompt < 1000 tokens
- 职责清晰，易于调试
- 可独立优化每个 Agent

---

## 代码结构速查

```
app/src/main/java/com/roubao/autopilot/
├── agent/              # AI Agent 层
│   ├── MobileAgent.kt  # 主循环
│   ├── Manager.kt      # 规划
│   ├── Executor.kt     # 执行
│   ├── ActionReflector.kt  # 反思
│   └── Notetaker.kt    # 记录
│
├── skills/             # Skills 层
│   ├── SkillManager.kt # 意图匹配
│   └── SkillRegistry.kt
│
├── tools/              # Tools 层
│   ├── ToolManager.kt
│   ├── SearchAppsTool.kt
│   ├── OpenAppTool.kt
│   └── ...
│
├── vlm/                # VLM 客户端
│   └── VLMClient.kt
│
├── controller/         # 设备控制
│   ├── DeviceController.kt  # Shizuku 控制
│   └── AppScanner.kt        # 应用扫描
│
└── ui/                 # 用户界面
    ├── screens/
    └── OverlayService.kt
```

---

## 快速开发指南

### 添加新 Tool

```kotlin
// 1. 继承 Tool 接口
class MyTool : Tool {
    override val name = "my_tool"
    override val description = "工具描述"
    
    override suspend fun execute(params: Map<String, Any?>): ToolResult {
        // 实现逻辑
        return ToolResult(success = true)
    }
}

// 2. 注册
ToolRegistry.register(MyTool())
```

### 添加新 Skill

在 `app/src/main/assets/skills.json` 添加：

```json
{
  "id": "my_skill",
  "name": "我的技能",
  "keywords": ["关键词"],
  "related_apps": [
    {
      "package": "com.example.app",
      "type": "delegation",
      "deep_link": "example://path"
    }
  ]
}
```

### 支持新 VLM 模型

```kotlin
val client = VLMClient(
    apiKey = "your-key",
    baseUrl = "https://your-api.com/v1",
    model = "your-model"
)
```

只要兼容 OpenAI Chat Completions API 即可。

---

## 性能数据

| 指标 | 数值 |
|------|------|
| 平均执行步数 | 5-15 步 |
| 每步耗时 | 3-8 秒 |
| 截屏耗时 | 200-500ms |
| VLM API 耗时 | 2-6 秒 |
| 动作执行耗时 | 100-500ms |

**优化点：**
- 图片压缩：减少 API 传输时间
- 本地缓存：已安装 App 列表
- 并行处理：多个 Agent 可并行调用 VLM

---

## 安全机制

| 机制 | 说明 |
|------|------|
| **敏感页面检测** | 检测到"支付"、"密码"等关键词自动停止 |
| **超时保护** | 最多执行 25 步自动停止 |
| **连续失败检测** | 3 次失败触发重新规划 |
| **悬浮窗控制** | 用户随时可手动停止 |
| **权限最小化** | 仅使用必要的 Shizuku 权限 |

---

## 技术栈

- **语言：** Kotlin 1.9+
- **UI：** Jetpack Compose
- **异步：** Coroutines
- **网络：** OkHttp
- **权限：** Shizuku
- **构建：** Gradle
- **最低 SDK：** Android 8.0 (API 26)

---

## 学习路径

1. **入门** - 阅读 [README](../README.md) 了解项目
2. **使用** - 按照快速开始指南安装使用
3. **理解架构** - 阅读本文档 (速览)
4. **深入实现** - 阅读 [完整分析文档](./IMPLEMENTATION_ANALYSIS.md)
5. **扩展开发** - 参考扩展性设计部分
6. **阅读源码** - 从 `MobileAgent.kt` 开始

---

## 常见问题

**Q: 为什么需要 Shizuku？**
A: 普通 App 无法执行 `input tap`、`screencap` 等命令，需要 ADB 权限。Shizuku 让 App 获得 ADB 权限，且无需 Root。

**Q: 支持哪些手机？**
A: Android 8.0+ 的所有手机，国产手机 (MIUI/ColorOS/HarmonyOS) 均支持。

**Q: VLM API 费用如何？**
A: 以阿里云通义千问为例，约 0.01 元/次调用。完成一个任务平均 0.1-0.2 元。

**Q: 可以离线使用吗？**
A: 目前不行，需要调用云端 VLM API。未来计划支持本地模型。

**Q: 如何保证安全？**
A: 有敏感页面检测、用户随时可停止、开源代码可审计。建议不要在无人监督时运行。

---

## 相关链接

- [完整实现分析](./IMPLEMENTATION_ANALYSIS.md)
- [项目主页](https://github.com/xiaojiang595/ai)
- [MobileAgent 原版](https://github.com/X-PLUG/MobileAgent)
- [Shizuku 项目](https://github.com/RikkaApps/Shizuku)

---

<p align="center">
  快速参考文档 | Made with ❤️ by Roubao Team
</p>
