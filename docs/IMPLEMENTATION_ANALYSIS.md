# 肉包 (Roubao) 实现原理分析

## 项目概述

肉包是一个**原生 Android AI 手机自动化助手**，基于视觉语言模型 (VLM) 实现智能手机操作。这是首款无需电脑的开源 AI 手机自动化解决方案。

**核心特点：**
- 完全原生 Kotlin 实现，摆脱 Python 依赖
- 基于 Shizuku 获取系统级权限，无需 Root
- 采用多 Agent 协作架构
- 实现 Tools + Skills 双层框架

---

## 技术架构

### 整体架构图

```
┌──────────────────────────────────────────────────────────────┐
│                         肉包 App                              │
├──────────────────────────────────────────────────────────────┤
│   UI 层 (Jetpack Compose)                                    │
│   ├─ HomeScreen: 主界面，输入指令                            │
│   ├─ SettingsScreen: 配置 API Key 和模型                     │
│   ├─ HistoryScreen: 查看执行历史                             │
│   └─ OverlayService: 悬浮窗，显示执行进度                    │
├──────────────────────────────────────────────────────────────┤
│   Skills 层 (意图识别与快速路径)                             │
│   ├─ SkillManager: 意图匹配和 Skill 调度                     │
│   ├─ SkillRegistry: Skill 注册表                             │
│   └─ skills.json: 配置文件，定义所有 Skills                  │
├──────────────────────────────────────────────────────────────┤
│   Tools 层 (原子能力封装)                                    │
│   ├─ ToolManager: 工具管理器                                 │
│   ├─ SearchAppsTool: 智能应用搜索                            │
│   ├─ OpenAppTool: 打开应用                                   │
│   ├─ DeepLinkTool: DeepLink 跳转                             │
│   ├─ ClipboardTool: 剪贴板操作                               │
│   ├─ ShellTool: Shell 命令执行                               │
│   └─ HttpTool: HTTP 请求                                     │
├──────────────────────────────────────────────────────────────┤
│   Agent 层 (多 Agent 协作，移植自 MobileAgent-v3)            │
│   ├─ MobileAgent: 主循环控制                                 │
│   ├─ Manager: 任务规划 Agent                                 │
│   ├─ Executor: 动作执行 Agent                                │
│   ├─ ActionReflector: 反思评估 Agent                         │
│   ├─ Notetaker: 笔记记录 Agent                               │
│   └─ InfoPool: 状态信息池                                    │
├──────────────────────────────────────────────────────────────┤
│   VLM Client 层 (视觉语言模型)                               │
│   └─ VLMClient: 统一 API 调用接口                            │
│       支持: Qwen-VL, GPT-4V, Claude 等                        │
├──────────────────────────────────────────────────────────────┤
│   Controller 层 (设备控制)                                   │
│   ├─ DeviceController: Shizuku 控制器                        │
│   └─ AppScanner: 应用扫描与搜索                              │
├──────────────────────────────────────────────────────────────┤
│   Shizuku (系统级权限)                                       │
│   └─ ShellService: AIDL 服务，执行特权命令                   │
└──────────────────────────────────────────────────────────────┘
```

---

## 核心实现原理

### 1. Agent 层 - 多 Agent 协作框架

肉包移植了 MobileAgent-v3 的多 Agent 架构，采用四个专业 Agent 协同工作。

#### 1.1 MobileAgent 主循环

**文件：** `app/src/main/java/com/roubao/autopilot/agent/MobileAgent.kt`

**核心流程：**

```kotlin
suspend fun runInstruction(instruction: String): AgentResult {
    // 1. Skill 层意图匹配
    val skillContext = skillManager?.generateAgentContextWithLLM(instruction)
    
    // 2. 初始化 InfoPool
    val infoPool = InfoPool(instruction = instruction)
    infoPool.skillContext = skillContext
    
    // 3. 主循环
    for (step in 1..maxSteps) {
        // 3.1 截屏
        val screenshot = controller.captureScreen()
        
        // 3.2 Manager 规划
        val managerPrompt = manager.getPrompt(infoPool)
        val planResult = vlmClient.predict(managerPrompt, listOf(screenshot))
        
        // 3.3 Executor 决策
        val executorPrompt = executor.getPrompt(infoPool)
        val actionResult = vlmClient.predict(executorPrompt, listOf(screenshot))
        
        // 3.4 执行动作
        val action = executor.parseAction(actionResult)
        val executeResult = executeAction(action)
        
        // 3.5 Reflector 反思
        val reflectorPrompt = reflector.getPrompt(infoPool, action)
        val reflectionResult = vlmClient.predict(reflectorPrompt)
        
        // 3.6 Notetaker 记录
        if (useNotetaker) {
            val notes = notetaker.generateNotes(infoPool)
            infoPool.importantNotes = notes
        }
        
        // 3.7 检查完成条件
        if (action.type == "FINISH") break
    }
}
```

**关键点：**
- **截屏-分析-执行** 循环
- 每个 Agent 负责不同职责，通过 InfoPool 共享状态
- 支持 Skill 上下文注入，提供任务指导

#### 1.2 Manager Agent - 任务规划

**职责：** 制定高层次计划，将复杂任务分解为子目标

**Prompt 策略：**
```kotlin
fun getPrompt(infoPool: InfoPool): String {
    if (infoPool.plan.isEmpty()) {
        // 初始规划
        return """
        User Request: ${infoPool.instruction}
        
        Available Skills: ${infoPool.skillContext}
        
        Make a high-level plan to achieve the request.
        Break down complex tasks into subgoals.
        """
    } else {
        // 更新规划
        return """
        Current Plan: ${infoPool.plan}
        Last Action: ${infoPool.lastAction}
        
        Update the plan based on progress.
        """
    }
}
```

#### 1.3 Executor Agent - 动作执行

**职责：** 决定下一步具体操作（点击、滑动、输入等）

**支持的动作类型：**
- `TAP`: 点击屏幕坐标
- `SWIPE`: 滑动（上下左右）
- `TYPE`: 输入文本
- `OPEN_APP`: 打开应用
- `PRESS_BACK`: 返回键
- `PRESS_HOME`: Home 键
- `ANSWER`: 返回答案
- `FINISH`: 任务完成

**动作解析：**
```kotlin
fun parseAction(response: String): Action {
    // 从 VLM 响应中解析动作
    // 格式: tap(500, 800) 或 type(text) 等
    val actionRegex = """(\w+)\((.*?)\)""".toRegex()
    val match = actionRegex.find(response)
    
    return when (match?.groupValues?.get(1)) {
        "tap" -> {
            val coords = match.groupValues[2].split(",")
            TapAction(coords[0].toInt(), coords[1].toInt())
        }
        "type" -> TypeAction(match.groupValues[2])
        // ...
    }
}
```

#### 1.4 ActionReflector Agent - 反思评估

**职责：** 评估动作执行效果，判断是否成功

**评估标准：**
- **A级 (Success):** 动作完全成功，达到预期效果
- **B级 (Partial):** 部分成功，但有未完成的部分
- **C级 (Failed):** 完全失败

```kotlin
fun getPrompt(infoPool: InfoPool, action: Action): String {
    return """
    Last Action: ${action.describe()}
    Current Screenshot: [attached]
    
    Evaluate the action result:
    - Did it achieve the expected outcome?
    - Rate: A (success), B (partial), C (failed)
    - Explain the reasoning.
    """
}
```

#### 1.5 Notetaker Agent - 笔记记录

**职责：** 记录重要信息，避免重复错误

```kotlin
fun generateNotes(infoPool: InfoPool): String {
    // 分析历史动作
    val failedActions = infoPool.actionHistory.filter { 
        it.outcome == "C" 
    }
    
    // 生成避免建议
    return if (failedActions.isNotEmpty()) {
        "Avoid these failed approaches: ${failedActions.joinToString()}"
    } else ""
}
```

#### 1.6 InfoPool - 状态信息池

**作用：** 在各 Agent 之间共享状态

```kotlin
data class InfoPool(
    val instruction: String,              // 用户指令
    var plan: String = "",                // 当前计划
    var completedPlan: String = "",       // 已完成的步骤
    var lastAction: String = "",          // 上一个动作
    var lastSummary: String = "",         // 上一个动作描述
    var actionOutcomes: List<String> = emptyList(),  // 动作结果历史
    var importantNotes: String = "",      // 重要笔记
    var skillContext: String = "",        // Skill 上下文
    var screenWidth: Int = 0,
    var screenHeight: Int = 0,
    var errorFlagPlan: Boolean = false    // 错误标记
)
```

---

### 2. Skills 层 - 意图识别与快速路径

Skills 层是肉包的**创新点**，提供比纯 GUI 自动化更高效的执行方式。

#### 2.1 Skill 定义

**文件：** `app/src/main/assets/skills.json`

```json
{
  "id": "order_food",
  "name": "点外卖",
  "description": "帮你点外卖、订餐",
  "keywords": ["点外卖", "叫外卖", "外卖", "点餐"],
  "related_apps": [
    {
      "package": "com.meituan.android.beam",
      "name": "小美",
      "type": "delegation",              // 委托类型
      "deep_link": "beam://www.meituan.com/home",
      "priority": 100
    },
    {
      "package": "me.ele",
      "name": "饿了么",
      "type": "gui_automation",          // GUI 自动化类型
      "priority": 60,
      "steps": ["打开饿了么", "搜索食物", "选择商家", "下单"]
    }
  ]
}
```

**Skill 类型：**
1. **Delegation (委托):** 通过 DeepLink 直接打开有 AI 能力的 App（如小美、豆包），让它完成任务。**一步到位，最快。**
2. **GUI 自动化:** 传统的截图-分析-操作循环，但有 Skill 提供的步骤指导。

#### 2.2 SkillManager - 意图匹配

**文件：** `app/src/main/java/com/roubao/autopilot/skills/SkillManager.kt`

**核心方法：**

```kotlin
suspend fun matchIntentWithLLM(query: String): LLMIntentMatch? {
    // 构建可用 Skills 列表
    val skillsInfo = buildString {
        for (skill in registry.getAll()) {
            append("- ID: ${skill.id}\n")
            append("  名称: ${skill.name}\n")
            append("  关键词: ${skill.keywords}\n")
        }
    }
    
    // 使用 LLM 进行语义匹配
    val prompt = """
    可用技能列表：
    $skillsInfo
    
    用户输入: "$query"
    
    返回 JSON:
    {
      "skill_id": "匹配的技能ID",
      "confidence": 0.0-1.0,
      "reasoning": "匹配理由"
    }
    """
    
    val result = vlmClient.predict(prompt)
    return parseIntentResponse(result)
}
```

**匹配流程：**
1. 加载所有 Skills 配置
2. 检查相关 App 是否已安装
3. 使用 LLM 进行语义理解和匹配
4. 返回最佳匹配的 Skill

#### 2.3 执行策略

**快速路径 (Delegation):**
```kotlin
if (skill.type == "delegation" && skill.confidence > 0.8) {
    // 直接 DeepLink 跳转
    deepLinkTool.execute(skill.deepLink)
    return AgentResult.success("已打开 ${skill.appName}")
}
```

**增强路径 (GUI 自动化):**
```kotlin
// 将 Skill 步骤注入 InfoPool
infoPool.skillContext = """
技能: ${skill.name}
建议步骤:
${skill.steps.joinToString("\n")}
"""

// 进入标准 Agent 循环，但有指导
runAgentLoop(infoPool)
```

---

### 3. Tools 层 - 原子能力封装

Tools 层提供底层操作的统一接口。

#### 3.1 Tool 接口定义

**文件：** `app/src/main/java/com/roubao/autopilot/tools/Tool.kt`

```kotlin
interface Tool {
    val name: String
    val description: String
    val parameters: List<ToolParameter>
    
    suspend fun execute(params: Map<String, Any?>): ToolResult
}

data class ToolResult(
    val success: Boolean,
    val data: Any? = null,
    val message: String = ""
)
```

#### 3.2 SearchAppsTool - 智能应用搜索

**支持多种搜索方式：**
- **包名精确匹配**
- **应用名称模糊匹配**
- **拼音搜索** (例如："weixin" → "微信")
- **语义搜索** (例如："聊天软件" → "微信")

```kotlin
class SearchAppsTool(private val appScanner: AppScanner) : Tool {
    override suspend fun execute(params: Map<String, Any?>): ToolResult {
        val query = params["query"] as? String ?: return failure()
        
        // 多策略搜索
        val results = listOf(
            appScanner.searchByPackage(query),
            appScanner.searchByName(query),
            appScanner.searchByPinyin(query),
            appScanner.searchBySemantic(query)
        ).flatten().distinctBy { it.packageName }
        
        return ToolResult(
            success = true,
            data = results
        )
    }
}
```

#### 3.3 OpenAppTool - 打开应用

```kotlin
class OpenAppTool(
    private val controller: DeviceController,
    private val appScanner: AppScanner
) : Tool {
    override suspend fun execute(params: Map<String, Any?>): ToolResult {
        val appName = params["app_name"] as? String ?: return failure()
        
        // 1. 搜索应用
        val app = appScanner.search(appName).firstOrNull() 
            ?: return failure("未找到应用")
        
        // 2. 执行 am start 命令
        val command = "am start -n ${app.packageName}/${app.mainActivity}"
        controller.executeShellCommand(command)
        
        return success("已打开 ${app.name}")
    }
}
```

#### 3.4 DeepLinkTool - DeepLink 跳转

```kotlin
class DeepLinkTool(private val controller: DeviceController) : Tool {
    override suspend fun execute(params: Map<String, Any?>): ToolResult {
        val uri = params["uri"] as? String ?: return failure()
        
        // 使用 am start 执行 DeepLink
        val command = "am start -a android.intent.action.VIEW -d '$uri'"
        controller.executeShellCommand(command)
        
        return success("已跳转")
    }
}
```

#### 3.5 ClipboardTool - 剪贴板操作

```kotlin
class ClipboardTool(private val context: Context) : Tool {
    override suspend fun execute(params: Map<String, Any?>): ToolResult {
        val operation = params["operation"] as? String
        
        return when (operation) {
            "set" -> {
                val text = params["text"] as? String
                clipboard.setPrimaryClip(ClipData.newPlainText("", text))
                success()
            }
            "get" -> {
                val text = clipboard.primaryClip?.getItemAt(0)?.text
                success(data = text)
            }
            else -> failure()
        }
    }
}
```

#### 3.6 ShellTool - Shell 命令执行

```kotlin
class ShellTool(private val controller: DeviceController) : Tool {
    override suspend fun execute(params: Map<String, Any?>): ToolResult {
        val command = params["command"] as? String ?: return failure()
        
        // 通过 Shizuku 执行特权命令
        val output = controller.executeShellCommand(command)
        
        return success(data = output)
    }
}
```

#### 3.7 HttpTool - HTTP 请求

```kotlin
class HttpTool : Tool {
    override suspend fun execute(params: Map<String, Any?>): ToolResult {
        val url = params["url"] as? String ?: return failure()
        val method = params["method"] as? String ?: "GET"
        
        val request = Request.Builder().url(url).build()
        val response = okHttpClient.newCall(request).execute()
        
        return success(data = response.body?.string())
    }
}
```

---

### 4. VLM Client 层 - 视觉语言模型集成

#### 4.1 VLMClient 实现

**文件：** `app/src/main/java/com/roubao/autopilot/vlm/VLMClient.kt`

**支持的模型：**
- 阿里云通义千问 (Qwen-VL)
- OpenAI GPT-4V
- Anthropic Claude
- 任何 OpenAI 兼容接口

```kotlin
class VLMClient(
    private val apiKey: String,
    private val baseUrl: String = "https://api.openai.com/v1",
    private val model: String = "gpt-4-vision-preview"
) {
    suspend fun predict(
        prompt: String,
        images: List<Bitmap> = emptyList()
    ): Result<String> {
        // 1. 编码图片为 Base64
        val encodedImages = images.map { bitmapToBase64Url(it) }
        
        // 2. 构建请求
        val requestBody = JSONObject().apply {
            put("model", model)
            put("messages", JSONArray().apply {
                put(JSONObject().apply {
                    put("role", "user")
                    put("content", JSONArray().apply {
                        // 文本内容
                        put(JSONObject().apply {
                            put("type", "text")
                            put("text", prompt)
                        })
                        // 图片内容
                        encodedImages.forEach { imageUrl ->
                            put(JSONObject().apply {
                                put("type", "image_url")
                                put("image_url", JSONObject().apply {
                                    put("url", imageUrl)
                                })
                            })
                        }
                    })
                })
            })
            put("max_tokens", 4096)
            put("temperature", 0.0)
        }
        
        // 3. 发送请求
        val request = Request.Builder()
            .url("$baseUrl/chat/completions")
            .addHeader("Authorization", "Bearer $apiKey")
            .post(requestBody.toString().toRequestBody())
            .build()
        
        // 4. 解析响应
        val response = client.newCall(request).execute()
        val json = JSONObject(response.body?.string())
        return json.getJSONArray("choices")
            .getJSONObject(0)
            .getJSONObject("message")
            .getString("content")
    }
    
    private fun bitmapToBase64Url(bitmap: Bitmap): String {
        val outputStream = ByteArrayOutputStream()
        bitmap.compress(Bitmap.CompressFormat.PNG, 100, outputStream)
        val base64 = Base64.encodeToString(outputStream.toByteArray(), Base64.NO_WRAP)
        return "data:image/png;base64,$base64"
    }
}
```

**重试机制：**
```kotlin
suspend fun predict(prompt: String, images: List<Bitmap>): Result<String> {
    var lastException: Exception? = null
    
    for (attempt in 1..MAX_RETRIES) {
        try {
            return callAPI(prompt, images)
        } catch (e: Exception) {
            lastException = e
            delay(RETRY_DELAY_MS * attempt)  // 指数退避
        }
    }
    
    return Result.failure(lastException!!)
}
```

---

### 5. Controller 层 - 设备控制

#### 5.1 DeviceController - Shizuku 控制

**文件：** `app/src/main/java/com/roubao/autopilot/controller/DeviceController.kt`

**核心功能：**

**5.1.1 绑定 Shizuku UserService**

```kotlin
class DeviceController(private val context: Context) {
    private var shellService: IShellService? = null
    
    fun bindService() {
        val userServiceArgs = Shizuku.UserServiceArgs(
            ComponentName(
                "com.roubao.autopilot",
                ShellService::class.java.name
            )
        )
        .daemon(false)
        .processNameSuffix("shell")
        
        Shizuku.bindUserService(userServiceArgs, serviceConnection)
    }
    
    private val serviceConnection = object : ServiceConnection {
        override fun onServiceConnected(name: ComponentName?, service: IBinder?) {
            shellService = IShellService.Stub.asInterface(service)
        }
    }
}
```

**5.1.2 截屏功能**

```kotlin
suspend fun captureScreen(): Bitmap = withContext(Dispatchers.IO) {
    // 1. 执行 screencap 命令
    val screenshotPath = "/data/local/tmp/autopilot_screen.png"
    executeShellCommand("screencap -p $screenshotPath")
    
    // 2. 读取图片文件
    val bytes = shellService?.readFile(screenshotPath)
    
    // 3. 解码为 Bitmap
    BitmapFactory.decodeByteArray(bytes, 0, bytes.size)
}
```

**5.1.3 点击操作**

```kotlin
suspend fun tap(x: Int, y: Int) {
    executeShellCommand("input tap $x $y")
}
```

**5.1.4 滑动操作**

```kotlin
suspend fun swipe(direction: String) {
    val (width, height) = getScreenSize()
    
    val command = when (direction) {
        "up" -> "input swipe ${width/2} ${height*3/4} ${width/2} ${height/4} 300"
        "down" -> "input swipe ${width/2} ${height/4} ${width/2} ${height*3/4} 300"
        "left" -> "input swipe ${width*3/4} ${height/2} ${width/4} ${height/2} 300"
        "right" -> "input swipe ${width/4} ${height/2} ${width*3/4} ${height/2} 300"
        else -> return
    }
    
    executeShellCommand(command)
}
```

**5.1.5 输入文本**

```kotlin
suspend fun inputText(text: String) {
    // 方法1: 使用剪贴板 (支持中文)
    clipboardManager?.setPrimaryClip(ClipData.newPlainText("", text))
    delay(100)
    executeShellCommand("input keyevent KEYCODE_PASTE")
    
    // 方法2: 直接输入 (仅英文数字)
    // executeShellCommand("input text \"${text.replace(" ", "%s")}\"")
}
```

**5.1.6 按键操作**

```kotlin
suspend fun pressBack() {
    executeShellCommand("input keyevent KEYCODE_BACK")
}

suspend fun pressHome() {
    executeShellCommand("input keyevent KEYCODE_HOME")
}
```

#### 5.2 ShellService - AIDL 特权服务

**文件：** `app/src/main/aidl/com/roubao/autopilot/IShellService.aidl`

```aidl
interface IShellService {
    String executeCommand(String command);
    byte[] readFile(String path);
    void writeFile(String path, in byte[] data);
}
```

**实现：** `app/src/main/java/com/roubao/autopilot/service/ShellService.kt`

```kotlin
class ShellService : IShellService.Stub() {
    override fun executeCommand(command: String): String {
        val process = Runtime.getRuntime().exec(command)
        val reader = BufferedReader(InputStreamReader(process.inputStream))
        return reader.readText()
    }
    
    override fun readFile(path: String): ByteArray {
        return File(path).readBytes()
    }
    
    override fun writeFile(path: String, data: ByteArray) {
        File(path).writeBytes(data)
    }
}
```

**为什么需要 AIDL 服务？**

Shizuku 通过 UserService 机制，让普通 App 可以在具有 ADB 权限的进程中执行代码。通过 AIDL 定义接口，主进程可以调用特权进程中的方法。

#### 5.3 AppScanner - 应用扫描与搜索

**文件：** `app/src/main/java/com/roubao/autopilot/controller/AppScanner.kt`

**功能：** 扫描设备已安装应用，支持多种搜索策略

```kotlin
class AppScanner(private val context: Context) {
    private val installedApps = mutableListOf<AppInfo>()
    
    fun scanInstalledApps() {
        val pm = context.packageManager
        val packages = pm.getInstalledApplications(PackageManager.GET_META_DATA)
        
        installedApps.clear()
        for (packageInfo in packages) {
            val appInfo = AppInfo(
                packageName = packageInfo.packageName,
                name = pm.getApplicationLabel(packageInfo).toString(),
                icon = pm.getApplicationIcon(packageInfo)
            )
            installedApps.add(appInfo)
        }
    }
    
    // 拼音搜索
    fun searchByPinyin(query: String): List<AppInfo> {
        return installedApps.filter { app ->
            val pinyin = Pinyin4j.getPinyin(app.name)
            pinyin.contains(query, ignoreCase = true)
        }
    }
    
    // 语义搜索 (可扩展，接入 embedding 模型)
    fun searchBySemantic(query: String): List<AppInfo> {
        // 简单的关键词映射
        val semanticMap = mapOf(
            "聊天" to listOf("微信", "QQ", "钉钉"),
            "外卖" to listOf("美团", "饿了么"),
            "视频" to listOf("抖音", "快手", "B站")
        )
        
        val keywords = semanticMap[query] ?: emptyList()
        return installedApps.filter { app ->
            keywords.any { it in app.name }
        }
    }
}
```

---

### 6. UI 层 - Jetpack Compose 实现

#### 6.1 主界面 (HomeScreen)

**文件：** `app/src/main/java/com/roubao/autopilot/ui/screens/HomeScreen.kt`

```kotlin
@Composable
fun HomeScreen(viewModel: MainViewModel) {
    var instruction by remember { mutableStateOf("") }
    
    Column(modifier = Modifier.fillMaxSize()) {
        // Logo 和标题
        Image(painter = painterResource(R.drawable.logo), ...)
        Text("肉包", style = MaterialTheme.typography.headlineLarge)
        
        // 输入框
        OutlinedTextField(
            value = instruction,
            onValueChange = { instruction = it },
            label = { Text("说出你想做的事") },
            placeholder = { Text("例如：帮我点个汉堡") }
        )
        
        // 执行按钮
        Button(
            onClick = { viewModel.executeInstruction(instruction) },
            enabled = instruction.isNotEmpty()
        ) {
            Text("开始执行")
        }
        
        // 状态显示
        if (viewModel.isRunning) {
            CircularProgressIndicator()
            Text("正在执行: 第 ${viewModel.currentStep} 步")
        }
    }
}
```

#### 6.2 悬浮窗 (OverlayService)

**文件：** `app/src/main/java/com/roubao/autopilot/ui/OverlayService.kt`

```kotlin
class OverlayService : Service() {
    private lateinit var windowManager: WindowManager
    private var overlayView: View? = null
    
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        showOverlay()
        return START_STICKY
    }
    
    private fun showOverlay() {
        val params = WindowManager.LayoutParams(
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
            PixelFormat.TRANSLUCENT
        )
        
        overlayView = LayoutInflater.from(this).inflate(R.layout.overlay_layout, null)
        windowManager.addView(overlayView, params)
        
        // 停止按钮
        overlayView?.findViewById<Button>(R.id.stopButton)?.setOnClickListener {
            onStopCallback?.invoke()
        }
    }
    
    companion object {
        private var onStopCallback: (() -> Unit)? = null
        
        fun show(context: Context, message: String, onStop: () -> Unit) {
            onStopCallback = onStop
            val intent = Intent(context, OverlayService::class.java).apply {
                putExtra("message", message)
            }
            context.startService(intent)
        }
    }
}
```

---

## 关键技术点总结

### 1. 为什么能脱离电脑？

**Shizuku 技术：**
- Shizuku 是一个优雅的权限提升方案
- 通过无线调试或 ADB 启动一次 Shizuku 服务后，就可以断开电脑
- App 通过 Shizuku 的 UserService 机制获得 ADB 级别权限
- 无需 Root，无需每次连接电脑

**原理：**
```
传统方案:
手机 <--USB--> 电脑 (运行 Python + ADB)
每次操作都需要通过电脑中转

肉包方案:
手机 App <--> Shizuku UserService (ADB 权限)
所有操作在手机本地完成
```

### 2. 原生 Android vs Python 方案

**Python 方案 (MobileAgent 原版):**
```
1. 电脑执行 `adb shell screencap -p /sdcard/screen.png`
2. 电脑执行 `adb pull /sdcard/screen.png`
3. Python 调用 VLM API 分析图片
4. Python 生成操作指令
5. 电脑执行 `adb shell input tap x y`
```

**肉包方案 (Kotlin 原生):**
```
1. App 通过 Shizuku 执行 screencap
2. App 直接读取图片数据
3. App 调用 VLM API 分析
4. App 生成操作指令
5. App 通过 Shizuku 执行 input tap
```

**优势：**
- 无需数据传输，延迟更低
- 无需电脑，随时随地可用
- 用户体验更好，一个 App 搞定

### 3. Skills 层的创新

**传统 GUI 自动化：**
- 每次都从头开始分析屏幕
- 效率低，容易出错
- 无法利用已有的 AI 能力

**肉包的 Skills 层：**
- **快速路径 (Delegation):** 对于"点外卖"这样的需求，如果用户安装了小美 AI，直接 DeepLink 打开小美，让它完成任务。一步到位。
- **增强路径 (GUI):** 对于没有 AI 能力的 App，提供步骤指导，提高成功率。

**示例：**
```
用户: "帮我点个汉堡"

方案1 (快速路径):
→ 检测到已安装小美 AI
→ DeepLink 打开: beam://www.meituan.com/home
→ 小美接管任务
→ 完成 ✅

方案2 (增强路径):
→ 未安装小美，但安装了美团
→ 注入 Skill 上下文: "建议步骤: 1. 打开美团 2. 搜索汉堡..."
→ Agent 根据指导操作
→ 完成 ✅
```

### 4. 多 Agent 协作的优势

**单 Agent 问题：**
- Prompt 过长，影响效果
- 无法分工，职责不清
- 难以优化和调试

**多 Agent 优势：**
- **Manager:** 专注高层次规划
- **Executor:** 专注具体动作
- **Reflector:** 专注效果评估
- **Notetaker:** 专注经验总结

每个 Agent 的 Prompt 更简洁，效果更好。

### 5. 错误处理与安全机制

**连续失败检测：**
```kotlin
if (infoPool.actionOutcomes.takeLast(3).count { it == "C" } >= 2) {
    infoPool.errorFlagPlan = true
    // 触发 Manager 重新规划
}
```

**敏感页面检测：**
```kotlin
fun detectSensitivePage(screenshot: Bitmap): Boolean {
    // 检测支付、密码等关键词
    val keywords = listOf("支付", "密码", "转账", "Pay", "Password")
    val ocrResult = performOCR(screenshot)
    
    return keywords.any { it in ocrResult }
}

if (detectSensitivePage(screenshot)) {
    stopExecution()
    showWarning("检测到敏感操作，已自动停止")
}
```

**超时保护：**
```kotlin
val maxSteps = 25  // 最多执行 25 步
for (step in 1..maxSteps) {
    // 执行逻辑
}
// 超过限制自动停止
```

---

## 与开源项目的对比

### 肉包 vs MobileAgent (阿里原版)

| 特性 | 肉包 | MobileAgent |
|------|------|-------------|
| 实现语言 | Kotlin (原生 Android) | Python |
| 运行环境 | 手机本地 | 需要电脑 |
| 网络依赖 | 仅 VLM API | 需要 ADB over Network |
| 用户体验 | 一个 App，开箱即用 | 需配置 Python 环境 |
| Skills 层 | ✅ 创新的双层架构 | ❌ 无 |
| 快速路径 | ✅ Delegation 模式 | ❌ 无 |

### 肉包 vs 豆包手机

| 特性 | 肉包 | 豆包手机 |
|------|------|----------|
| 价格 | 免费开源 | 3499+ 元 |
| 硬件要求 | 任何 Android 8+ 手机 | 指定工程机 |
| 模型选择 | 支持多种 VLM | 仅豆包模型 |
| 可定制性 | 完全开源，可自定义 | 闭源 |
| Skills 扩展 | 可添加自定义 Skills | 未知 |

---

## 技术栈

### 核心技术
- **Kotlin 1.9+** - 主要开发语言
- **Jetpack Compose** - 现代化 UI 框架
- **Coroutines** - 异步编程
- **Shizuku** - 权限提升框架

### 依赖库
```gradle
// AndroidX
implementation("androidx.core:core-ktx:1.12.0")
implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.6.2")
implementation("androidx.activity:activity-compose:1.8.1")

// Compose
implementation(platform("androidx.compose:compose-bom:2023.10.01"))
implementation("androidx.compose.ui:ui")
implementation("androidx.compose.material3:material3")

// 网络
implementation("com.squareup.okhttp3:okhttp:4.12.0")

// Shizuku
implementation("dev.rikka.shizuku:api:13.1.5")
implementation("dev.rikka.shizuku:provider:13.1.5")

// JSON
implementation("org.json:json:20231013")
```

---

## 构建与运行

### 环境要求
- Android Studio Hedgehog+
- JDK 17
- Android SDK 34
- Kotlin 1.9+

### 构建步骤

```bash
# 克隆仓库
git clone https://github.com/xiaojiang595/ai.git
cd ai

# 构建 Debug 版本
./gradlew assembleDebug

# 安装到设备
./gradlew installDebug
```

### 配置使用

1. **安装 Shizuku**
   - 从 Google Play 或 GitHub 下载
   - 通过无线调试或 ADB 启动

2. **配置 API Key**
   - 打开肉包 App
   - 进入设置页面
   - 输入 VLM API Key (例如阿里云通义千问)

3. **授权权限**
   - 在 Shizuku 中授权肉包
   - 授予悬浮窗权限

4. **开始使用**
   - 在主界面输入指令
   - 点击"开始执行"
   - 查看悬浮窗显示的执行进度

---

## 扩展性设计

### 添加新 Tool

```kotlin
// 1. 创建 Tool 类
class NewTool : Tool {
    override val name = "new_tool"
    override val description = "新工具描述"
    
    override suspend fun execute(params: Map<String, Any?>): ToolResult {
        // 实现逻辑
        return ToolResult(success = true)
    }
}

// 2. 在 ToolManager 中注册
ToolRegistry.register(NewTool())
```

### 添加新 Skill

```json
// 在 skills.json 中添加配置
{
  "id": "new_skill",
  "name": "新技能",
  "description": "技能描述",
  "keywords": ["关键词1", "关键词2"],
  "related_apps": [
    {
      "package": "com.example.app",
      "name": "示例应用",
      "type": "delegation",
      "deep_link": "example://path"
    }
  ]
}
```

### 支持新 VLM 模型

```kotlin
// VLMClient 已支持 OpenAI 兼容接口
// 只需配置 baseUrl 和 model
val client = VLMClient(
    apiKey = "your-api-key",
    baseUrl = "https://your-vlm-endpoint.com/v1",
    model = "your-model-name"
)
```

---

## 总结

肉包是一个**技术创新**和**工程实践**并重的项目：

### 技术创新
1. **原生 Android 实现** - 首个 Kotlin 原生的手机 AI Agent
2. **Skills 双层架构** - 快速路径 + GUI 自动化的完美结合
3. **Shizuku 集成** - 优雅地解决权限问题

### 工程实践
1. **多 Agent 协作** - 清晰的职责分工
2. **模块化设计** - Tools、Skills、Agent 三层解耦
3. **用户体验** - 精美的 UI，完善的错误处理

### 应用价值
1. **零门槛** - 普通用户也能使用 AI 自动化
2. **开源免费** - 任何人都可以使用和改进
3. **高扩展性** - 方便添加新功能和适配新场景

---

## 参考资料

- [MobileAgent](https://github.com/X-PLUG/MobileAgent) - 阿里达摩院的原版 Python 实现
- [Shizuku](https://github.com/RikkaApps/Shizuku) - Android 权限管理框架
- [Claude Code](https://claude.ai/claude-code) - Tools/Skills 架构灵感来源
- [通义千问 VL](https://help.aliyun.com/zh/dashscope/developer-reference/qwen-vl-api) - 视觉语言模型 API

---

**文档生成时间:** 2025-12-10  
**项目版本:** 1.0.0  
**作者:** 肉包团队
