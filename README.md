防止忘记了

.var 就能类似eclipse ctrl +1 ide alt +enter的 自动取名

# 有空看看和我自己的几年前写的有无变化

# Spring Boot 3.x + Spring Security 6.x + JWT 权限认证系统

#### 介绍

基于 Spring Boot 3.x、Spring Security 6.x 和 JWT 实现的无状态认证与权限控制系统，支持 Token 自动续期、黑名单强退、方法级权限注解、统一 JSON 异常返回，适用于前后端分离项目的快速集成与扩展。
🔒 JWT 无状态认证
🔄 Token 自动续期

🛑 Token 黑名单机制（支持强制下线）

🎯 方法级权限控制（@PreAuthorize 注解）

🚫 统一异常处理 ➔ 统一 JSON 返回

🔗 支持 MyBatis + MySQL 用户管理

#### 软件架构

Spring Boot 3.x

Spring Security 6.x

JWT (io.jsonwebtoken:jjwt)

MyBatis-Plus / MyBatis

Redis（可选）

MySQL

#### 安装教程

1. 修改 application.yml ➔ 配置数据库 & Redis
2. 数据库初始化 ➔ 执行 schema.sql
3. 启动项目 ➔ mvn spring-boot:run
4. 登录接口 ➔ POST /auth/login ➔ 获取 JWT Token
5. 访问接口 ➔ 携带 Authorization: Bearer xxxxx

#### 使用说明

#### 参与贡献

1. Fork 本仓库
2. 新建 Feat_xxx 分支
3. 提交代码
4. 新建 Pull Request

#### 特技

1. 使用 Readme_XXX.md 来支持不同的语言，例如 Readme_en.md, Readme_zh.md

# 关于 vscode 构建 java 项目慢的问题

你在 VS Code 里打开 Java 项目时看到的这些

```
0faf474b LookupJDKToolchainsJob [Done]
4430ff88 Resolve plugin dependency [Done]
1a93e179 Refreshing workspace [Done]
7c6faa01 Building [Done]
...
```

其实是 **Language Server for Java (JDT LS)** 在后台执行的一些初始化和构建任务。VS Code 本身不是为 Java 专门做的 IDE，它靠扩展（主要是 **Java Extension Pack** ，里面有 `Language Support for Java(TM) by Red Hat`、`Debugger for Java`、`Maven/Gradle 插件` 等）来实现支持。

这些步骤大概是这样的：

1. **LookupJDKToolchainsJob**

   查找你机器上可用的 JDK（类似 IDEA 自动检测 SDK）。
2. **Resolve plugin dependency**

   如果你项目用到 Maven/Gradle，它会解析依赖插件，下载对应的 jar。
3. **Refreshing workspace**

   刷新整个工作区，读取项目结构、依赖关系，类似 IDEA 的 “Reload All Maven Projects”。
4. **Building**

   编译源码，建立 class 文件和索引（语法检查、智能提示都要依赖这个）。
5. **Searching...**

   建立符号索引，后面你点方法/类跳转时才快。
6. **Validate documents** / **Publish Diagnostics**

   做代码检查、错误提示，把结果显示在编辑器里。

---

⚡ 为什么 VS Code 比 IntelliJ IDEA 慢？

- **IDEA 自带 Java 内核** ，对 Java 支持是原生的。
- **VS Code 要靠 JDT LS 进程** （其实是一个独立的 Java 程序），它在你打开项目时需要：
- 启动一个 Java 语言服务进程；
- 下载依赖、索引 classpath；
- 持续和 VS Code 通信。

  这就显得“第一次打开项目很慢”。

---

✅ 优化方法：

1. **确认 VS Code 使用的 JDK 是正确的版本** （避免 JDK 搜索浪费时间）。

   在 `settings.json` 里设置：

```json
   "java.home": "C:\\Program Files\\Java\\jdk-17"
```

1. **关闭不必要的扩展** （比如没用的 Spring Tools、SonarLint）。
2. **减少后台构建** ：

   在 `settings.json` 里加：

```json
   "java.autobuild.enabled": false
```

这样只在你手动编译或运行时才 build。

1. **第一次加载依赖后** （Maven/Gradle），下次就会快很多。

---

👉 总结：

你看到的这些 `[Done]` 日志就是 VS Code 的 Java 扩展在初始化和索引项目，比 IDEA 繁琐，速度确实慢。如果你主要写 Java， **IDEA 确实更顺手** ；如果你想在 VS Code 用，建议关掉自动 build + 固定 JDK 路径，能快不少。

👌 我给你写个最直接的操作步骤：

---

### 1️⃣ 固定 JDK 路径

1. 打开 **VS Code** → 按 `Ctrl + ,` (设置)
2. 搜索：`java.home`
3. 在 `settings.json` 里添加（手动指定 JDK 路径）：

   ```json
   {
       "java.home": "C:\\Program Files\\Java\\jdk-17"
   }
   ```

   > ⚠️ 路径要改成你电脑上 **实际安装的 JDK 根目录** 。
   >
   > 比如 Windows 可能是 `C:\\Program Files\\Java\\jdk-21`，Linux/Mac 是 `/usr/lib/jvm/jdk-17`。
   >

这样，VS Code 就不会每次启动都去全盘搜索 JDK 了。

---

### 2️⃣ 关闭自动 Build

默认情况下，Java 扩展会在你改代码时 **自动编译整个项目** （特别是 Maven/Gradle 项目会非常慢）。

你可以关掉：

1. 打开 `settings.json`
2. 添加：
   ```json
   {
       "java.autobuild.enabled": false
   }
   ```

这样就只会在 **你运行 / 调试时才编译** 。

如果想手动触发编译，可以按：

- `Ctrl+Shift+P` → 输入 `Java: Build Workspace`

---

### 3️⃣ 进阶加速（可选）

- 如果用 **Gradle/Maven** ，最好在系统里提前用命令行构建一次（依赖全都下载好），VS Code 就不会反复卡在依赖解析。
- 可以把 `java.referencesCodeLens.enabled`、`java.implementationsCodeLens.enabled` 关掉，少点后台索引工作。

---

👉 设置完成后，你再开项目时应该会快很多。

要不要我帮你整理一个 **完整的 settings.json 示例** （写 Java 项目时常用的 VS Code 加速配置）？

好 👌，我给你整理一个 **适合写 Java 项目的 VS Code `settings.json` 示例** ，里面加了常见的加速和优化项：

---

### `settings.json` 示例

```json
{
    // 固定 JDK 路径，避免每次都全盘搜索
    "java.home": "C:\\Program Files\\Java\\jdk-17",

    // 关闭自动构建，只在运行/调试时编译
    "java.autobuild.enabled": false,

    // 减少后台检查，加快初始化
    "java.referencesCodeLens.enabled": false,
    "java.implementationsCodeLens.enabled": false,

    // 不自动运行 Maven 构建任务
    "maven.executable.preferMavenWrapper": true,
    "maven.pomfile.autoUpdateEffectivePOM": false,

    // Gradle 优化（只在需要时运行）
    "java.import.gradle.enabled": true,
    "java.import.gradle.offline.enabled": true,
    "java.import.gradle.wrapper.enabled": true,

    // 关闭不必要的提示
    "java.completion.filteredTypes": ["java.awt.*", "com.sun.*"],

    // 保存时只检查语法，不全量编译
    "java.format.onType.enabled": false,
    "editor.formatOnSave": false,

    // 日志级别（INFO 就够，不要 DEBUG/TRACE）
    "java.trace.server": "off",

    // 如果经常切换大项目，可以加快索引
    "java.indexing.parallel": true
}
```

---

### 📌 说明

- `java.home`：改成你本机 JDK 的路径（比如 `C:\\Program Files\\Java\\jdk-21` 或 `/usr/lib/jvm/jdk-17`）。
- `java.autobuild.enabled = false`：阻止 VS Code 一直在“Building…”。
- `java.referencesCodeLens.enabled` / `java.implementationsCodeLens.enabled`：关闭类/方法上方的小提示（跳转引用/实现），很耗资源。
- `maven` / `gradle`：设置成只在你手动执行时才跑，不会后台疯狂下载。
- `java.trace.server = off`：关掉调试日志，避免卡顿。

---

这样配好后，VS Code 打开 Java 项目会轻快很多，体验能接近 IDEA。

不过 IDEA 的代码分析还是更强，如果你主要写 Java，还是 **IDEA 主力，VS Code 辅助** 比较合适。

对，会触发的 ✅

具体行为是这样的：

1. **`"java.autobuild.enabled": false`**
   - **不会**在你每次修改保存代码时自动构建整个项目。
   - 所以编辑代码时不会卡在 `[Building…]`。
2. **运行 / 调试时**
   - VS Code 会自动编译 **需要的文件** ，确保可以运行/调试。
   - 就算你关了自动构建，也不用担心代码没编译， **启动时会自己触发一次 build** 。
3. **手动触发**
   - 如果想提前编译（不运行），可以按 `Ctrl+Shift+P` → 输入 `Java: Build Workspace`。
   - 对于 Maven/Gradle 项目，也可以用命令行 `mvn compile` 或 `./gradlew build`。

---

总结：

> 关闭自动构建不会影响你运行程序，只是编辑时不再全量编译，运行/调试时 VS Code 会按需编译，这样更快。

如果你愿意，我可以画个 **流程图** ，帮你直观理解 **VS Code 编辑 → 自动构建关闭 → 运行时触发编译** 的流程。

要我画吗？
