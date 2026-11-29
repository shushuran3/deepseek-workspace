# Unity 2D 像素垂直切片技术选型（《网咖夜班》）

> 研究范围：PC / Steam、2D 像素、单场景、三个夜班（45–60 分钟）垂直切片的技术底座。
> 产出定位：**选型 + 理由 + 风险**，不写实现代码。
> 完成时间：2026-11-29。所有 Unity 条目以该日可访问的 **Unity 6.3 LTS（6000.3）** 文档为准。
> 对应票：[#3](https://github.com/shushuran3/deepseek-workspace/issues/3)

## 0. 读法与证据等级

| 标记 | 含义 |
| --- | --- |
| **【一手】** | 本次直接抓取并逐字读到官方文档正文（Unity Manual / 包文档 / 官方集成文档） |
| **【二手】** | 官方文档只抓到索引/标题，或来自媒体报道、搜索摘要，未逐字核对 |
| **【推断】** | 基于上面两类事实做的工程判断，不是文档原话（性能预算、参数取值属此类） |

抓取状态说明：`docs.unity3d.com` 的 Unity 6 页面会 302 到 `docs.unity.com`（MUI 单页应用，正文由 JS 渲染，抓取只有样式表）。
因此 URP 与 2D 相关条目改抓 **docs.unity.cn/6000.3/Documentation/Manual/**（Unity 中国官方镜像，静态 HTML，内容同源）。
凡只能读到索引的，一律降级为【二手】。未核实项集中在 **第六节**，实现前需人工点开确认。

术语：**PPU** = Pixels Per Unit（每 Unity 单位多少像素）；**RT** = Render Texture；**TMP** = TextMeshPro；
**PPC** = Pixel Perfect Camera 组件；**班次** = 一个夜班，游戏的最小结算单位。

---

## 一、结论摘要

**推荐栈一句话**：Unity 6.3 LTS + **2D URP（2D Renderer）** + Pixel Perfect Camera（640×360 / PPU 16 / Upscale RT + Windowbox）
+ Input System 1.14 + **Yarn Spinner 3（对话）+ ScriptableObject（事件与数值）** + Newtonsoft 版本化 JSON 存档
+ uGUI + TMP 中文动态 SDF 字体 + Aseprite Importer + Sprite Atlas V2 + IL2CPP。

关键决定（每条的理由与代价见第三节）：

| # | 决定 | 一句话理由 |
| --- | --- | --- |
| D1 | 2D URP，不用 Built-in | Unity 6 的 2D 工具链（2D Renderer / Light2D / Shader Graph 2D）只在 URP 上；Built-in 官方定位是"通用、可定制性有限"，且 2D 光照在该管线下无对应实现 |
| D2 | 世界相机开 Upscale Render Texture + Point 过滤，UI 用 Screen Space Overlay 原生分辨率 | 世界保持整数倍放大不抖动，中文文本不跟着被 640×360 放大 |
| D3 | 只做 2 个 Light Blend Style，关 Normal Map，光照 RT scale 0.5 | 每个 blend style 就是一张 RT，normal map 每层批次再开全尺寸 RT；夜班氛围用 2 个 style 足够 |
| D4 | Yarn Spinner 3 做对话，ScriptableObject 做事件/数值 | 本项目是"对话量大但分支浅"的生活模拟，Yarn 自带 Unity 集成与本地化；事件表本质是数据，不该塞进叙事脚本 |
| D5 | 存档 = 版本号 + Newtonsoft JSON + 原子写入 + 迁移函数链 | JsonUtility 不处理字典/多态/缺字段，切片阶段就该定版本迁移，后补成本极高 |
| D6 | uGUI + TMP 全包，UI Toolkit 暂不引入 | 切片期只有 HUD/对话/账本三类界面，uGUI 与 TMP 的配合是确定性最高的路径 |

---

## 二、选型矩阵

| 维度 | 选项 | 结论 | 主要代价 |
| --- | --- | --- | --- |
| 渲染管线 | 2D URP / Built-in | **2D URP** | 需维护 URP Asset 与 2D Renderer Data；自定义 shader 要走 Shader Graph 或手写 HLSL |
| 像素对齐 | PPC / 手写相机脚本 | **PPC** | 参数一次定死，改参考分辨率等于重排所有美术 |
| 输入 | Input System / 旧 Input Manager | **Input System 1.14** | 需要 .inputactions 资产与代码生成步骤；旧 Asset Store 输入插件不兼容 |
| 对话 | Ink / Yarn Spinner / 自研 SO | **Yarn Spinner 3**（Ink 为备选） | 引入外部包与版本升级风险；Yarn 语法表达能力弱于 Ink |
| 事件/数值 | SO / CSV / 代码常量 | **ScriptableObject** | 需要自建编辑器校验；SO 改数值不易做 diff review |
| 存档 | JsonUtility / Newtonsoft / 二进制 | **Newtonsoft** | 包体与 AOT 注意项；序列化面变大要自己收口 |
| UI | uGUI / UI Toolkit | **uGUI + TMP** | 大量列表/账本界面时 uGUI 布局成本高 |
| 字体 | 静态图集 / 动态 SDF | **动态 SDF + 预烘常用字** | 图集内存与首次显示卡顿需管理 |
| 导入 | Aseprite Importer / 手切 PNG | **Aseprite Importer** | 强行绑定 .aseprite 源文件；美术须装 Aseprite |
| 构建 | Mono / IL2CPP | **IL2CPP + x86_64** | 构建慢、需处理反射裁剪 |

---

## 三、推荐栈（逐项：选择 / 理由 / 代价）

### 3.1 引擎版本：Unity 6.3 LTS（6000.3）

- **选择**：Unity 6.3 LTS，锁定具体补丁号（6000.3.x），团队统一版本，不用 Tech Stream。
- **理由**：6.3 是当前 LTS 线；官方 What's New 明确其 2D 侧的两项对本项目直接相关：低层 2D 物理 API（Box2D v3 集成，`UnityEngine.LowLevelPhysics2D`），以及 **2D Renderer 现在能和 Sprite 一起渲染 Mesh Renderer / Skinned Mesh Renderer**（可受 2D Lights 影响、可被 Sprite Mask 作用、开 `Sort 3D As 2D` 后与 Sprite 一起排序）【一手，S4】。后者是"2D 场景里塞 3D 感的显示器/霓虹管/招牌"的现成通路，不必为此换管线。
- **代价/风险**：6.3 部分 URP 子页文档标题仍写 "6.3 Beta"（我抓到的是 Beta 版页面），说明文档与发布节奏存在滞后；以 Release Notes 与实际编辑器版本为准。另：低层 2D 物理是**新增 API**，生态与教程少，切片期不要依赖它，沿用 `Rigidbody2D`/`Collider2D`。

### 3.2 渲染管线：2D URP（2D Renderer），不用 Built-in

- **选择**：从 Unity Hub 的 **2D (URP)** 模板起步，Renderer 用 2D Renderer，2D Renderer Data 里 **Default Material Type = Lit**（需要被灯影响的 Sprite），需要无视光照的（UI、发光贴图、VFX）单独用 Unlit 材质。
- **理由**：
  1. 官方文档把三条预置管线并列：URP 是"可定制的 SRP，跨平台可伸缩"；Built-in 是"通用管线，**可定制性有限**"【一手，S5】。没有一条官方表述支持"新 2D 项目选 Built-in"。
  2. 2D 光照、Shader Graph 2D、Sprite Lit 工作流整套挂在 URP 的 2D Renderer 上；Built-in 没有 Light2D。
  3. 本项目要"夜班 + 台灯 + 显示器冷光 + 街景霓虹"的氛围差，2D 光照是卖点的一部分，不是可选项。
- **代价**：
  - URP 的 2D Renderer Data 有一批必须显式决定的开关：`Use Depth/Stencil Buffer`（默认开，官方说不用 Sprite Mask 等特性时可关掉换性能）【一手，S3】；`Camera Sorting Layer Texture` 与其 Downsampling；`HDR Emulation Scale`。这些不是"装上就完事"，需要人负责。
  - 一旦依赖 URP 的 2D 特性（Light2D、Renderer Feature），回退 Built-in 的成本接近重做渲染层 —— 这个决定要一次做对。
- **不要做的事**：不要为了"以后可能要 3D"上 URP 3D Renderer；不要混用 Built-in 的 `Standard` 材质。

### 3.3 Pixel Perfect Camera 具体参数

URP 的 PPC 组件属性（官方参考页逐条读到）【一手，S1】：

| 属性 | 官方定义 | 本项目取值 |
| --- | --- | --- |
| **Asset Pixels Per Unit** | 一个场景单位由多少像素构成，**必须与场景里所有 Sprite 的 PPU 一致** | **16**（16px 网格；角色 24–32px 高 = 1.5–2 单位） |
| **Reference Resolution** | 资产设计时的原始分辨率，从该分辨率放大才能保持像素干净 | **640 × 360**（16:9；×3 = 1920×1080，×2 = 1280×720，整数倍友好） |
| **Crop Frame** | 宽高比不一致时怎么处理：裁切视口并加黑边以匹配参考分辨率 | **Windowbox**（16:9 之外加黑边；黑边区由原生分辨率 UI 覆盖） |
| **Grid Snapping → Upscale Render Texture** | 默认按"最接近全屏分辨率的像素完美分辨率"渲染；开启后先把场景渲到一张尽量接近 Reference Resolution、且保持全屏宽高比的临时 RT，再放大到全屏 | **开启** |
| **Grid Snapping → Pixel Snapping** | 渲染时把 Sprite Renderer 吸附到基于 Asset PPU 的世界网格，**阻止亚像素移动**，但不改 Transform 坐标 | **开启**（配合整数步长相机） |
| **Filter Mode**（仅 Stretch Fill 时可选） | 默认 Retro AA（按参考分辨率整数倍放大后再双线性补到目标分辨率）；也可选 Point（可能破坏像素完美） | 不适用（我们不用 Stretch Fill）；若被迫用，选 **Retro AA** |
| **Current Pixel Ratio** | 显示当前 Sprite 相对原始尺寸的放大比例 | 运行时只读，用于 UI 提示"当前 3×" |

关键取舍：

- **Upscale Render Texture 的代价是"整个世界（含挂在世界里的文字/粒子）都被同一张低分辨率 RT 放大"**。所以中文对话、账本、HUD **必须放在 Screen Space Overlay 的 Canvas 上**，按原生分辨率渲染。这是本方案里最重要的一条纪律：**世界像素化，UI 不像素化**。
- 相机正交尺寸由参数推出：`orthographicSize = 360 / (2 × 16) = 11.25`，可见区 40 × 22.5 单位 —— 足够放下一个 20 座位的网咖大厅 + 柜台 + 后场切边。
- **亚像素移动**：Pixel Snapping 开启后，相机不要用 `Lerp`/`SmoothDamp` 平滑跟随，改用整数像素步进（每帧位置量化到 1/16 单位），否则会出现"一卡一卡"的观感漂移。这条不是文档结论，是【推断】，但属于该组件的直接后果。
- **退路**：觉得角色在 640×360 下占比太小，可整体降到 480×270（PPU 仍 16）。缩放账要算清：480×270 在 1080p 下是 ×4 整数倍，但在 720p 下是 ×2.67 非整数倍；640×360 在 1080p（×3）与 720p（×2）都是整数倍，所以更稳。无论选哪个，都要在美术动工前定死。

### 3.4 输入系统：Input System 1.14（新）

- **选择**：装 `com.unity.inputsystem` 1.14，**Active Input Handling = Input System Package (New) only**；用 `.inputactions` 资产 + 生成的 C# 包装类 + 一个 `InputReader` ScriptableObject 做订阅收口。
- **理由**：官方文档明确 Input System 是"更新、更灵活的系统，定位为旧 Input Manager 的替代品"，安装时会提示自动停用旧系统【一手，S6】。本项目输入面很窄（WASD/鼠标点击/数字键/Esc/可选手柄），Action Map 化能一次性解决"UI 打开时要屏蔽世界输入"这个必然出现的需求。
- **代价**：代码生成步骤进版本库会带来 merge 噪音（生成文件放 `Assets/Scripts/Input/Generated/`，并在 .gitattributes 标 `-merge`）；团队要习惯 Action/Interaction/Processor 三层抽象。

### 3.5 对话与事件数据：Yarn Spinner 3 + ScriptableObject 混合

三个候选的真实差异（这一段的价值在"为什么不选另外两个"）：

| 维度 | Ink（inkle） | Yarn Spinner 3 | ScriptableObject 自研 |
| --- | --- | --- | --- |
| 文本载体 | `.ink` 纯文本，knot/stitch + weave 语法 | `.yarn` 节点 + 命令，语法更轻 | 资产字段，需自建编辑 UI |
| 中文 | UTF-8 纯文本，天然支持；注意换行与标点宽度 | 同左；Yarn 3 的本地化走行 ID + 字符串表 | 完全自控 |
| 分支/变量条件 | 最强：织体（weave）、`VAR`、逻辑表达式、tunnel/thread | 够用：`<<if>>`、变量、节点跳转 | 自己写条件求值器 |
| Unity 集成 | 官方 `ink-unity-integration`，编译 .ink → JSON，带 Ink Player 预览；**不含成品对话 UI** | 官方 Unity 包，自带 Dialogue Runner / Line View 预制体 / 变量存储接口 / 本地化流程 | 一切自建（打字机、选项、存档、本地化） |
| 集成成本 | 中：要自己搭 UI 与打字机 | **低**：预制体改皮肤即可跑 | 高：编辑器工具 + 运行时 + 本地化三套 |
| 适合的分支密度 | 高（文字冒险、状态机式叙事） | 中低（生活模拟、RPG 对话） | 极低（模板化台词） |

- **选择**：
  - **对白、旁白、一次性事件台词** → **Yarn Spinner 3**，只用它的 Dialogue Runner + 自定义 Line View（TMP + 打字机 + 选项按钮），变量走它的存储接口。
  - **事件表、需求衰减、班次时间轴、经济数值、顾客/任务定义** → **ScriptableObject**，一个 `NightShiftConfig` + 若干 `EventDefinition` / `CustomerDefinition` / `UpgradeDefinition`，用 `[CreateAssetMenu]` 建，用自定义 Editor 做校验（ID 唯一、引用不为空）。
  - 两者接口只有一处：Yarn 命令 `<<event start_night_2>>` / `<<give item>>` 通过一个 `YarnCommandBinder` 调到 SO 驱动的系统。**叙事脚本不持有游戏状态，游戏系统不拼字符串。**
- **理由**：本项目的文本量在"生活模拟"量级（上千行台词、大量短句、少量深分支），不是"文字冒险"量级；Yarn 的节点+条件足够表达，而它的 Unity 侧交付物（Runner/LineView/本地化）正好是自研最花时间的那部分。Ink 的表达力优势在这里用不上，反而要多写一层 UI 与状态桥接。
- **代价**：引入外部包 → 升级受上游节奏约束；Yarn 命令是字符串，编译器不校验，需要自己加一层静态检查（启动时扫一遍所有 `.yarn` 的 `<<>>` 命令名，与注册表比对）。这条是【推断】的工程措施。

### 3.6 存档：版本化 JSON（Newtonsoft）+ 原子写入 + 迁移链

- **选择**：
  - `SaveData` 根对象带 `saveVersion`（int）；序列化用 **Newtonsoft.Json**（Unity 官方 NuGet 包 `com.unity.nuget.newtonsoft-json`），**不用 `JsonUtility`**。
  - 写入策略：写 `save.tmp` → `File.Replace`/`Move` 覆盖 `save.json`；同时保留 `save.bak`（上一次成功存档）。
  - 迁移：`IMigration { int From; void Apply(JObject); }` 注册表，加载时按 `saveVersion` 顺序执行到当前版本。
  - 存档粒度：**每个班次结束一次自动存档 + 班次内一个检查点**（对应地图"Not yet specified"里的"单班即存还是三班连续"，本方案支持两者：三班连续 = 班次结束存、开局不重置）。
- **理由**：`JsonUtility` 的硬限制（不支持 `Dictionary`、多态、`null` 与缺字段容错、顶层必须是 class/struct）会在"事件表用字典索引""升级条目多态"这两处第一次就撞墙；Newtonsoft 直接给出 `JObject` 这条迁移通路 —— **迁移能力才是存档方案的核心指标**，不是序列化速度。
- **代价**：IL2CPP + 裁剪下 Newtonsoft 依赖反射，需要 `link.xml` 保护或改用 `AOT` 友好的转换器；包体 +~1MB（可接受）。另：**Yarn 的变量状态要一起存**（通过其 Variable Storage 接口序列化），否则读档后台词条件会错位 —— 这是最容易漏的一条。

### 3.7 2D 光照：Light2D + 2 个 Blend Style，关 Normal Map

- **选择**：全局 Light2D（基础环境光）+ 点光（台灯/显示器/街灯）+ 少量 Freeform/Sprite 光（霓虹、招牌）；Blend Styles **只留 2 个**（Default + Additive）；所有 Light2D 的 **Normal Map 关掉**；Light Render Texture Scale 保持默认 0.5。
- **理由（官方给的性能账，逐条）**【一手，S2】：
  - "最简单的提性能办法是减少 blend style 数量。**每个 blend style 都是一张需要渲染并上传的 Render Texture**"；简单场景一个就够，常见用 2 个。
  - "2D 光照依赖**屏幕空间**的 Light Render Texture"，默认 **0.5× 屏幕分辨率**；更小更快但有瑕疵，半分辨率在多数情况下几乎看不出。
  - **Layer Batching**：Sorting Layer 能被批量合并的前提是"共享同一组灯"；光照集合不同的层各自多一组 RT。
  - **Normal Map 目前非常昂贵**：开启后会为每个层批次创建一个**全尺寸** RT 做深度预通道。
- **代价**：关掉 Normal Map 意味着 Sprite 没有立体感，只能靠美术画死光影 —— 对像素风来说这本来就是主流做法，不算损失。2 个 blend style 的上限要在美术规范里写死（"发光物体只能用 Additive 那一层"），否则会有人加第三个。

### 3.8 UI：uGUI（Unity UI 2.0）+ TMP，全切片统一

- **选择**：所有界面用 uGUI（Canvas + TMP），Canvas 分三层：`HUD`（班次时钟/需求条）、`Dialogue`（对话框/选项）、`Modal`（账本/升级/暂停）。全部 **Screen Space - Overlay**，放在 PPC 影响之外。
- **理由**：官方对 Unity UI 的定位是"GameObject 驱动的 UI 系统，用组件 + Game View 布局"，这是本项目最需要的可预期性【一手，S8】；TMP 是 uGUI 生态里唯一成熟的中文文本方案（见 3.9）。UI Toolkit 的运行时能力在 Unity 6 已可用，但**世界空间 UI、动画与 TMP 等文本特性的配合仍需额外验证**，切片期不值得为它承担不确定性。
- **代价**：账本/升级这类"表格 + 滚动列表"界面用 uGUI 要手写 Layout 与对象池，工作量比 UI Toolkit 的 ListView 大。若第二部要做重度管理界面，可在那时局部切 UI Toolkit（两者可以共存）。
- **纪律**：UI 不做像素对齐（不做 PPC 的 UI 缩放），字号用偶数、行高按 4px 网格对齐，视觉上用"像素边框九宫格"而不是缩小整张 UI 贴图。

### 3.9 中文字体：TMP 动态 SDF + 预烘常用字集

- **选择**：源字体用 **思源黑体 / Noto Sans SC**（SIL OFL，可商用）；生成 TMP Font Asset：
  - Atlas Population Mode = **Dynamic**，**Multi Atlas Textures = 开**；
  - Sampling Point Size ≈ **48–64**，Padding ≈ **5–9**（SDF 精度决定放大后的边缘质量）；
  - Atlas 尺寸 **1024×1024**、Render Mode = SDFAA；
  - **构建前用"剧本全量文本 + 常用 3500 字"生成静态字符集预烘**，动态模式只兜底生僻字。
- **理由**：中文字符集无法像英文那样一次全塞进一张图集；纯动态会在玩家第一次看到某个字时触发生成 → 对话打字机最容易在这里卡一下。**预烘 = 把不确定性挪到构建期**。这条是【推断】，但方向由 TMP 的图集机制决定。
- **代价**：多图集 = 多 draw call 与多张纹理常驻（1024² 的 Alpha8 图集约 1MB/张，常用字量级下需 4–6 张，属【推断】的估算）；花在字体上的内存要与"世界只有 640×360"的省下来的显存一起算总账。

### 3.10 资产导入：Aseprite Importer + Sprite Atlas V2

- **选择**：
  - `.aseprite` / `.ase` 源文件直接进工程，用 **2D Aseprite Importer**（官方包 `com.unity.2d.aseprite`，官方文档写明 **在 2021.3.28 / 2022.3.2 / 2023.1 / 2023.2.0a19 及更新版本的 2D 或 2D URP 新工程里预装**，本项目的 6.3 URP 模板因此开箱可用）【一手，S7】。
  - 导入设置（美术规范，写进 `Assets/Art/README`）：
    - Texture Type = Sprite，**Sprite Mode = Multiple**（角色/道具走图集），PPU = **16**（与 PPC 的 Asset PPU 一致，文档原话要求"match this value to the PPU of all sprites"）；
    - **Filter Mode = Point**，**Compression = None**，**Generate Mip Maps = off**，**sRGB = on**；
    - **Mesh Type = Full Rect**（Tight 会改变 pivot 与包围盒，像素对齐下容易出 1px 偏移）；
    - 图集：**Sprite Atlas V2**，按"角色 / 场景道具 / UI"三张，Padding ≥ 2（Point 过滤下防边缘串色），**Allow Rotation = off**，**Tight Packing = off**。
- **理由**：Aseprite Importer 把"图层/标签/帧"直接映射成 Sprite 与 Animation Clip，省掉"导出 PNG 表 → 手切 → 对帧"的整条流水线，这是像素项目最值钱的一个官方工具。
- **代价**：工程与美术工具链强绑定 .aseprite 源文件（二进制，Git 必须走 LFS + 锁）；若美术用 Photoshop，则该包无用，退回 PNG + Sprite Editor。

### 3.11 构建与低端 PC 预算

- **选择**：Windows x86_64 Standalone，**IL2CPP**，Api Compatibility Level = .NET Standard 2.1，**Managed Stripping Level = Medium**（Newtonsoft/Yarn 反射面用 `link.xml` 保住），Compression = LZ4HC，关闭 `Development Build`，开 `Incremental GC`。
- **帧预算（1080p / 60fps，【推断】，需在目标机上量）**：

| 项 | 目标 | 手段 |
| --- | --- | --- |
| 总帧时间 | ≤ 16.6ms | — |
| CPU 主线程 | ≤ 6ms | 事件/需求用 tick 分帧；避免每帧 LINQ/字符串拼接 |
| GPU | ≤ 6ms | 648×360 世界 RT 放大；光照 RT 0.5×；2 blend style |
| Draw Call | ≤ 150 | Sprite Atlas 三张 + Sorting Layer 收敛 |
| SetPass Call | ≤ 30 | 同材质合并；避免每个 Sprite 独立材质 |
| GC Alloc | 稳态 **0 B/frame** | 对象池（顾客/飘字/特效）、结构化 `StringBuilder`、缓存组件引用 |
| 常驻内存 | ≤ 1.5GB | 图集/字体图集是主要变量，需实测 |

- **低端机定义**：Intel UHD 620 / Vega 8 级核显 + 8GB 内存 + 1080p。本项目 2D + 小分辨率世界 RT，GPU 不是瓶颈，**瓶颈会先出现在 CPU 侧的"每帧遍历所有顾客/事件"和 GC 上**。
- **代价**：IL2CPP 构建慢（首次 10 分钟级）、反射类库（Newtonsoft、Yarn 的动态部分）需要 AOT 保护清单；Stripping 过猛会在真机上炸，必须在切片期就每周末出一版 IL2CPP 包验证。

### 3.12 Git 与美术资产

- **选择**：
  - Unity 侧设置：Version Control = **Visible Meta Files**，Asset Serialization = **Force Text**，`.gitignore` 覆盖 `Library/ Temp/ Logs/ Obj/ Build/ UserSettings/ MemoryCaptures/`。
  - `.gitattributes`：`*.png *.psd *.aseprite *.ase *.wav *.ogg *.ttf *.otf` → `filter=lfs diff=lfs merge=lfs -text`；`*.unity *.prefab *.asset *.mat` → `text merge=unityyamlmerge`（或直接禁止合并：冲突即重做）。
  - **`.aseprite` / `.psd` 用 `git lfs lock`**：二进制文件无法合并，"先锁后画"是唯一可靠纪律。
  - **单场景是最大冲突源**：场景里只放"系统根节点 + 相机 + Canvas"，所有内容做成 **Prefab** 与 **ScriptableObject**，场景本身几乎不改 —— 这样两个人同时改内容不会撞同一个 `.unity` 文件。
- **代价**：LFS 有配额（GitHub 免费 1GB 存储 / 1GB 月流量），像素资源体积小但 .psd 大；超出需买数据包或换托管。`unityyamlmerge` 对 Prefab 的合并仍然经常产生语义错误，团队默认"宁可重做不要合并"。

---

## 四、风险与缓解

| # | 风险 | 触发信号 | 缓解 |
| --- | --- | --- | --- |
| R1 | **分辨率选错**（640×360 太小/太大），美术返工 | 首周做出柜台场景后角色占比明显不对 | 第一个可玩场景前用占位图跑 3 个候选分辨率（480×270 / 640×360 / 960×540），一天内定死 |
| R2 | **UI 被世界 RT 一起放大**，中文糊 | 对话文字边缘发虚 | 纪律：UI Canvas 一律 Screen Space Overlay；加一条 Editor 检查（世界相机下禁止挂 Canvas） |
| R3 | 2D 光照 blend style 膨胀 | 有人加了第三个 style | 美术规范写死 2 个；PR 检查 2D Renderer Data 的 diff |
| R4 | **Ink / Yarn 二选一后迁移成本高** | 写到 300 行台词发现表达力不够 | 先写"一个班次的全部对话"做压力测试（含条件分支 + 变量 + 中文标点），再定；文本与逻辑接口用命令绑定层隔离，换引擎只改绑定层 |
| R5 | **存档迁移缺失**，后期改结构即坏档 | 第一次改 `SaveData` 字段 | 第一天就带 `saveVersion` 与迁移注册表；写一个"旧档加载"单测 |
| R6 | IL2CPP + 反射裁剪在真机崩 | 编辑器正常、打包后 Newtonsoft/Yarn 报 `MissingMethod` | `link.xml` + 每周 IL2CPP 出包验证；CI 里跑一次最小构建 |
| R7 | 中文字体图集内存/首次显示卡顿 | 打字机在生僻字处顿一下 | 构建期预烘常用字 + 全剧本字符集；生僻字才走动态 |
| R8 | 单场景 + 多人协作 = 场景冲突 | `.unity` 反复冲突 | 场景只留系统根与 Canvas，内容全 Prefab/SO |
| R9 | LFS 配额耗尽导致推不上去 | `this exceeds GitHub's file size limit` | 早期就量体积；.psd 不进 LFS 或只在本地保留 |
| R10 | 6.3 LTS 文档与实现有滞后（部分页面标 Beta） | 文档行为与实际不符 | 以 Release Notes + 编辑器实测为准；关键结论回写本文件并标注版本 |

---

## 五、来源

| 编号 | 来源 | URL | 抓取状态 |
| --- | --- | --- | --- |
| S1 | Unity Manual 6.3 — Pixel Perfect Camera component reference for URP | https://docs.unity.cn/6000.3/Documentation/Manual/urp/2d-pixelperfect-ref.html | 【一手】全文读到 |
| S2 | Unity Manual 6.3 — Optimizing 2D lights（方法篇） | https://docs.unity.cn/6000.3/Documentation/Manual/urp/2d-lights-optimize-methods.html | 【一手】全文读到 |
| S3 | Unity Manual 6.3 — 2D Renderer asset component reference | https://docs.unity.cn/6000.3/Documentation/Manual/urp/2DRendererData-overview.html | 【一手】全文读到 |
| S4 | Unity Manual 6.3 — New in Unity 6.3 LTS | https://docs.unity.cn/6000.3/Documentation/Manual/WhatsNewUnity63.html | 【一手】2D 段读到 |
| S5 | Unity Manual 6.3 — Introduction to render pipelines | https://docs.unity.cn/6000.3/Documentation/Manual/render-pipelines-overview.html | 【一手】全文读到 |
| S6 | Input System 1.14 包文档 | https://docs.unity.cn/Packages/com.unity.inputsystem@1.14/manual/index.html | 【一手】首页读到 |
| S7 | 2D Aseprite Importer 1.1 包文档 | https://docs.unity.cn/Packages/com.unity.2d.aseprite@1.1/manual/index.html | 【一手】首页读到 |
| S8 | Unity UI (uGUI) 2.0 包文档 | https://docs.unity.cn/Packages/com.unity.ugui@2.0/manual/index.html | 【一手】首页读到 |
| S9 | Yarn Spinner 官方文档（入口） | https://docs.yarnspinner.dev/ | 【二手】只读到站点骨架，未读到 Runner/本地化正文 |
| S10 | Unity 2D 与 URP 索引页 | https://docs.unity.cn/6000.3/Documentation/Manual/urp/2d-index.html | 【一手】索引读到 |
| S11 | Unity 6.3 LTS 发布报道（CG Channel, 2025-12） | https://www.cgchannel.com/2025/12/unity-6-3-lts-is-out-see-5-key-features-for-games-artists/ | 【二手】仅用于确认"6.3 已在 2025 年末发布" |
| S12 | docs.unity.com 单页应用（抓取失败说明） | https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/2d-urp/2d-pixelperfect/ref | 【抓取受限】正文由 JS 渲染，HTML 内无内容 |

---

## 六、未核实清单（实现前必须人工确认）

1. **Yarn Spinner 3 的确切 API 与最小 Unity 版本**（Dialogue Runner 组件名、Line View 预制体形态、变量存储接口签名、本地化是否强依赖 Unity Localization / Addressables）。本文只按"官方 Unity 包 + 自带对话 UI"这一层描述，S9 未读到正文 → 标【二手】。
2. **Ink 的 Unity 集成包细节**（`inkle/ink-unity-integration` 的版本、.ink→JSON 编译链、是否仍随包提供 Ink Player 示例）。本次直连 GitHub 文档路径 404 → 相关描述按公开常识写，标【推断/二手】。
3. **Newtonsoft 的官方包名 `com.unity.nuget.newtonsoft-json`** 与 Unity 6.3 下的版本号 —— 未抓取包文档确认。
4. **TMP 是否已并入 `com.unity.ugui` 2.0**（Unity 6 起 TextMeshPro 的归属变化）—— 未抓取确认，实现时以 Package Manager 实际列表为准。
5. **Unity 6.3 LTS 的官方支持窗口截止日期**（LTS 支持年限）—— 未抓取官方支持政策页。
6. **本文所有性能数字**（帧预算、Draw Call 上限、字体图集张数、内存）均为【推断】，必须在目标低端机（UHD 620 级）实测后回填。
7. **Box2D v3 低层 2D 物理 API 的可用性与限制** —— 只从 What's New 读到存在，未读 API 文档；本文建议不依赖它。
