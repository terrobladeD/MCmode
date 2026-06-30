# CLAUDE.md

> 这是本项目给所有 Claude Code agent(主 agent、subagent、reviewer、tester)继承的工作约定。
> 每个 agent 开工前先读这份文件。

---

## 0. 项目与环境(事实,不要凭记忆改)

- **游戏**:Minecraft Java Edition **1.19.2**
- **Mod 加载器**:**Forge 43.3.2**(经典 Forge,**不是** NeoForge —— NeoForge 不支持 1.19.2)
- **JDK**:**Java 17**(1.19.2 的硬要求,别用 21)
- **构建工具**:**ForgeGradle**(`./gradlew`),不是 NeoGradle
- **IDE**:IntelliJ IDEA
- **mappings**:官方 Mojang mappings(可选叠加 Parchment 拿到参数名)

填写项(开工时补全):
- mod id:`<待填,如 myflightmod>`
- 主包名:`<待填,如 com.blade.flightmod>`
- 主类:`<待填>`

> ⚠️ 注意:`.minecraft\versions\...` 是**游戏运行目录**,不是开发目录。本项目根目录是单独的 **Forge MDK 项目**,反编译源码也在这里的 Gradle 缓存里,不在 `.minecraft`。

---

## 1. 头号铁律:改原版行为前,先读真实源码,不要猜

ForgeGradle 在首次构建时会把 Minecraft **反编译并用社区 mappings 还原成人类可读的 Java 源码**(方法名是 `setDeltaMovement`、`onGround` 这种,带参数名)。这不是破解,是官方支持的 modding 流程。

**任何涉及原版行为的实现,先去这份反编译源码里 grep 出真实实现,照着写。禁止凭训练记忆编 API。**

- 反编译源码根目录:`<首次运行后由 agent 定位并填到这里>`
  - 定位方法:首次构建成功后,搜索 Gradle 缓存中还原后的 MC 源码(`Player.java`、`Entity.java`、`TorchBlock.java` 等),确认根目录后回填本行。在那之前,所有 agent 必须先完成定位再写涉及原版的代码。
- 例:要做飞行,先读 `Player` / `LivingEntity` / `Entity` 里 `setDeltaMovement`、`fallDistance`、`abilities.flying`、`onGround` 的真实定义,而不是猜方法名。

**为什么:** 模型训练数据常落后于当前版本,会自信地写出旧版才有或根本不存在的方法。把"猜 API"换成"读 API"是本项目可靠性的根基。

---

## 2. "完成"的定义 = 过完所有客观闸门(机器自判,不打扰人)

implementer agent 自己循环迭代,直到下面**全绿**才算 done。绿了的部分不需要人 review。

1. `./gradlew build` —— 干净编译,无 error。
2. `./gradlew runClient` —— 能启动、不崩;解析 `logs/latest.log` 抓 exception。
3. **gametest** —— 能用 Forge/MC 内建 GameTest 自动验证的机制,写并跑通自动化测试。
4. lint —— 无未使用 import、无明显告警。

报错→读日志→修,这个闭环交给 agent 自己跑,别每步问人。

---

## 3. 必须停下来问人(升级协议)

能自走的(写 JSON、样板代码、本地化文件)直接做。下列情况**必须停,向人汇报后再动**:

- 任何会**改动 spec / 验收标准**的事。
- 任何你在**猜 API**、反编译源码里查不到对应实现、或不确定该版本是否存在该方法。
- 任何**玩法手感 / 平衡性 / 设计取舍**的判断(这是人的职责)。
- 任何涉及 **client/server 同步**且无法用 gametest 客观验证的逻辑(见 §5)。

---

## 4. 向人汇报的格式(reviewer agent 产出)

reviewer **必须是独立的新上下文 agent**,不能是写代码的那个(写的人对自己代码有偏向)。reviewer 对着 spec 做对抗性检查,产出结构化报告,目的是**替人分诊**,把注意力导到该看的那 5%:

```
## 本次做了什么
- <每个 feature 一行>

## 客观闸门(人扫一眼)
- build: ✅ / runClient: ✅ / gametest: ✅(N 个) / lint: ✅

## 我做了但没把握的决策  ← 人重点读这段
- <列出 agent 自己也不确定的选择>

## 只有人能判的(显式标出)
- 玩法手感:<...>
- 设计取舍:<...>
- API 真实性终审:<列出涉及原版 API 的关键调用,标注是否已在反编译源码中核对过>

## diff 按风险分级
- 低(样板 JSON,可跳过):<文件>
- 中(扫一眼):<文件>
- 高(请读这几行):<文件:行号>
```

> 诚实前提:LLM 审 LLM 共享盲区,reviewer 缓解但不根治。可靠性主要来自 §2 的客观闸门(事实),reviewer 负责暴露问题,人负责 §3 的不可化约部分。

---

## 5. Minecraft / Forge 已知坑(每个 agent 都要警惕)

- **client/server 同步(最大的坑)**:MC 移动是客户端预测、服务端权威。飞行这类改 motion 的功能是经典 desync 陷阱。涉及实体状态改动时,想清楚这段逻辑跑在哪一端、是否需要包同步(`SimpleChannel` / network packet)。**这块 gametest 难覆盖,必须在报告里显式标出来让人验,禁止一笔带过。**
- **注册系统**:方块/物品/实体走 `DeferredRegister` + `RegistryObject`(1.19.2 Forge 写法),别用更老或更新版本的注册方式。
- **数据生成**:配方、战利品表、模型、blockstate、语言文件等大量 JSON 一律用 **data generator** 产出,然后自己核对输出,别手敲一堆 JSON。
- **资源文件命名**:贴图/模型/blockstate 的路径和命名严格对应 registry name,大小写敏感,错一个就静默失效。

---

## 6. 工作流约定

- **spec 先行**:每个 feature 先有带明确验收标准的 spec(人批),再实现。
- **按 feature 纵切,不按技术层横切**:一个 feature(如"飞行")= 一个纵向切片(逻辑+渲染+按键+同步),由**一个** agent 从头做到尾。并行发生在**互不碰文件的 feature 之间**(用 git worktree),不在单个紧耦合 feature 内部硬塞并行 agent。
- **流程角色按生命周期分**:implementer → reviewer(独立上下文)→ tester。这是按生命周期拆,不是按技能拆活。

---

## 7. 美术资源

贴图(16×16 像素画)由**人**来做或用专门像素工具。agent 不要试图生成最终贴图;可以生成占位贴图并在报告里标注"需替换"。
