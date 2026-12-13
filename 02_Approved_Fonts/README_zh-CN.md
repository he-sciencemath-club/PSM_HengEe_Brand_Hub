# 02 — 学会核准字体库与使用指南

**Persatuan Sains & Matematik, Sekolah Menengah (J.K.) Heng Ee（恒毅中学 数理学会）**<br>
语言：简体中文 · [English](README.md)

本目录存放学会海报、视频、简报、公函与奖状使用的核准字体。所有字体均采用 **SIL Open Font License 1.1（OFL-1.1）**。使用或再分发字体时，须在每个字体文件夹中保留对应许可证。

> **核心原则：**本目录只收录静态 `.ttf` 字体。不要将这些字族的可变字体与核准静态字体混装，以免目标软件显示多个家族或字重选项，影响跨平台一致性。

## 1. 字体清单

| 文件夹 | 字体家族 | 收录字重 | 主要用途 | 授权 |
| :--- | :--- | :--- | :--- | :--- |
| `01_Montserrat/` | **Montserrat** | 常规（400）、斜体、中等（500）、中等斜体、半粗（600）、半粗斜体、粗体（700）、粗体斜体、特粗（800）、特粗斜体、黑体（900） | 拉丁字母标题与视觉焦点：英文/马来文海报标题、活动标签、视频吸睛标题、人物名条第一行。 | SIL OFL 1.1 |
| `02_Inter/` | **Inter** | 常规（400）、斜体、中等（500）、中等斜体、半粗（600）、半粗斜体、粗体（700）、粗体斜体 | 拉丁字母正文与信息文字：日期、地点、规则、斜体学名、人物职位、双语字幕与片尾名单。 | SIL OFL 1.1 |
| `03_Noto_Sans_SC/` | **Noto Sans SC（思源黑体）** | 常规（400）、中等（500）、半粗（600）、粗体（700）、特粗（800） | 简体中文标题、正文、字幕、按钮与奖状抬头的核准字体。 | SIL OFL 1.1 |
| `04_JetBrains_Mono/` | **JetBrains Mono** | 常规（400）、斜体、中等（500）、中等斜体、半粗（600）、粗体（700）、粗体斜体 | 数理和技术等宽文字：竞赛编号、时间码、倒计时、公式、代码、短网址与片尾职衔。 | SIL OFL 1.1 |
| `05_Cinzel/` | **Cinzel** | 常规（400）、半粗（600）、粗体（700） | 仪式感衬线字体，仅用于正式奖状（`Sijil Penghargaan`）和牌匾标题。 | SIL OFL 1.1 |

## 2. 字体使用对照

### A. 学会标志 — 不得重新打字

| 元素 | 规范 |
| :--- | :--- |
| 英文会徽字标 `PERSATUAN SAINS & MATEMATIK` / `SEKOLAH MENENGAH (J.K.) HENG EE` | 不得使用字体重新制作。必须使用 `01_Master_Logos/` 中的官方矢量 SVG 或高清裁边 PNG。 |
| 会徽中文 `恒毅中学` / `数理学会` | 不得重打或修改。使用带白色衬底的官方母版，或核准的白色徽标卡片（V1/V2）。 |

### B. 海报与宣传物料

| 元素 | 英文 / 马来文 | 简体中文 | 排版说明 |
| :--- | :--- | :--- | :--- |
| 活动主标题 | **Montserrat** 特粗（800）或粗体（700） | **Noto Sans SC** 特粗（800）或粗体（700） | 拉丁字距 `−0.02em`；短全大写标题可用 `+0.04em`；行高 `1.08–1.15`。中文字号应比同级拉丁文字小 `6–8%`。 |
| 超大数字 / 年份 / 奖金（如 `2026`、`RM 500`、`61°`） | **Montserrat** 黑体（900）或特粗（800） | — | 仅用于视觉焦点数字或竞赛口号。 |
| 分类标签 / 小标题 / 卡片标题 | **Montserrat** 半粗（600）或中等（500） | **Noto Sans SC** 半粗（600）或中等（500） | 例如 `BENGKEL STEM`、`PERTANDINGAN`、`NOTIS MESYUARAT`。 |
| 紧急行动按钮 / 延长期限徽章 | **Montserrat** 粗体（700）或 **Inter** 半粗（600） | **Noto Sans SC** 粗体（700）或半粗（600） | 白字置于 `61°` 斜切的 `#EC1A24` 红色徽章上；字号至少 `14 pt` / `19 px`。 |
| 日期 / 时间 / 地点 / 费用标签 | **Inter** 粗体（700） | **Noto Sans SC** 半粗（600）或中等（500） | 可配合 `#F4F7FB` 卡片及 `#2D308D` / `#00AAEA` 小图标。 |
| 正文 / 规则 / 详情 | **Inter** 常规（400） | **Noto Sans SC** 常规（400） | 使用句首字母大写式（Sentence Case）。拉丁行高 `1.35–1.45`，中文行高 `1.45–1.55`。印刷最小 `9 pt`，社媒图最小 `26–28 px`。 |
| 拉丁学名 / 外文词汇 / 备注 | **Inter** 斜体（400）或中等斜体（500） | **Noto Sans SC** 常规（400） | 例如 *Homo sapiens*、*Guru Penasihat*。不得将中文伪斜或倾斜。 |
| 二维码短网址 / 竞赛编号 / 公式 | **JetBrains Mono** 常规（400）或中等（500） | — | 利用等宽排版区分 `0`/`O` 与 `1`/`l`。导出前须在目标软件检查较少见的公式符号。 |

### C. 视频制作（`16:9` 与 `9:16`）

| 元素 | 英文 / 马来文 | 简体中文 | 制作说明 |
| :--- | :--- | :--- | :--- |
| Tier 1 标准片头（`4–4.5s`） | 官方预渲染母版 | 官方预渲染母版 | 使用 `04_Video_Asset_Kit/01_Intros_PreRendered/` 中的文件；不得重新输入母版文字。 |
| Tier 2 短视频吸睛标题（`9:16`，前 `2.5s`） | **Montserrat** 特粗（800） | **Noto Sans SC** 特粗（800）或粗体（700） | 白字 `#FFFFFF` 放在深色 `#070A20` 圆角胶囊底框内。 |
| Tier 2 小型学会角标（`PSM SMJK Heng Ee`） | **Montserrat** 半粗（600）或 **Inter** 半粗（600） | — | 与 V3 徽记一起放在左上安全区（`y ≈ 280 px`）。 |
| Tier 3 正式活动标题卡（`6–8s`） | 标题用 **Montserrat** 粗体（700），主题/年份用 **Inter** 中等（500） | 标题用 **Noto Sans SC** 粗体（700），副题用中等（500） | 适用于数理周开幕、集会回顾与颁奖典礼。 |
| 人物名条第一行（姓名） | **Montserrat** 粗体（700） | **Noto Sans SC** 粗体（700） | 字号 `32–36 px`；白底用 `#070A20` 字，深底用 `#FFFFFF` 字。 |
| 人物名条第二行（职位/班级） | **Inter** 中等（500） | **Noto Sans SC** 中等（500） | 字号 `22–24 px`；白底用 `#2D308D` 字，深底用 `#00AAEA` 字，例如 `Pengerusi / 5S1`。 |
| 双语字幕 | **Inter** 半粗（600）；重点词可用半粗斜体 | **Noto Sans SC** 中等（500） | `16:9` 用 `44–52 px`，`9:16` 用 `54–64 px`；每屏最多两行（拉丁文每行不超过 38 字符，中文不超过 18 字）。 |
| Tier 1 横屏片尾（`16:9` CTA 与社媒账号） | **Montserrat** 半粗（600）+ **Inter** 中等（500）+ URL 使用 **JetBrains Mono** 常规（400） | **Noto Sans SC** 中等（500） | 例如 `Terima Kasih / Thank You / 谢谢观看`、`@psm_hengee`。 |
| Tier 2 片尾人员名单（`8–12s`） | 职衔用 **JetBrains Mono** 粗体（700）/中等（500）或 **Montserrat** 半粗（600）；姓名用 **Inter** 常规（400）/中等（500） | **Noto Sans SC** 常规（400）/中等（500） | 使用静态分页卡片，不使用快速滚动名单；版权文字用 Inter 常规。 |
| Tier 3 竖屏行动按钮（`9:16`） | **Montserrat** 粗体（700） | **Noto Sans SC** 粗体（700）或半粗（600） | 白字放在 `#EC1A24` 红色胶囊按钮上，避开底部 `440 px` UI 遮挡区。 |
| 时间码 / 倒计时 / 数据标记 | **JetBrains Mono** 粗体（700）或中等（500） | — | 等宽数字可避免计时数字位置跳动。 |

### D. 奖状与牌匾

| 元素 | 英文 / 马来文 | 简体中文 | 说明 |
| :--- | :--- | :--- | :--- |
| 奖状标题（`SIJIL PENGHARGAAN` / `CERTIFICATE OF ACHIEVEMENT`） | **Cinzel** 半粗（600） | **Noto Sans SC** 粗体（700） | Cinzel 仅限正式奖状与牌匾标题，不得用于日常海报或社媒正文。 |
| 获奖等级（`JOHAN` / `CHAMPION`） | **Cinzel** 粗体（700） | **Noto Sans SC** 粗体（700） | — |
| 礼仪引导语（`DENGAN INI DISAHKAN` / `PRESENTED TO`） | **Cinzel** 常规（400） | **Noto Sans SC** 中等（500） | — |
| 得奖者姓名 | **Montserrat** 粗体（700）或 **Cinzel** 粗体（700） | **Noto Sans SC** 粗体（700） | 检查中文姓名的字形完整、清晰。 |
| 获奖说明 / 日期 / 签名栏职衔 | **Inter** 常规（400）或中等（500） | **Noto Sans SC** 常规（400） | — |

### E. 简报、会议记录与 STEM 讲义

| 元素 | 英文 / 马来文 | 简体中文 | 说明 |
| :--- | :--- | :--- | :--- |
| 简报封面 / 章节标题 | **Montserrat** 粗体（700） | **Noto Sans SC** 粗体（700） | — |
| 简报正文 / 公函 / 会议记录 | **Inter** 常规（400）、粗体（700）或斜体（400） | **Noto Sans SC** 常规（400）或中等（500） | 对外导出 PDF 时建议嵌入字体。 |
| 公式 / 表格数字 / 代码 | **JetBrains Mono** 常规（400）或中等（500）；Inter 仅用于其字形覆盖到的符号 | **Noto Sans SC** 常规（400） | 等宽字体适用于数字纵向对齐。导出前确认目标软件支持所用符号。 |

## 3. 三语排版与可读性

1. **中文视觉字号：**中文与英文/马来文并列或上下排列时，Noto Sans SC 建议比 Montserrat/Inter 小约 `6–8%`（例如拉丁文字 `24 pt` 配中文 `22 pt`；拉丁文字 `48 pt` 配中文 `44–45 pt`）。
2. **中文不使用斜体：**Noto Sans SC 没有斜体字重。不要对中文使用伪斜体或剪切变形。
3. **颜色对比：**
   - 白底 `#FFFFFF` 上不得使用小号青蓝字 `#00AAEA`（对比度 `2.65:1`）。白底小字链接改用 `#0076A8` 或 `#2D308D`；青蓝文字只放在 `#070A20` 或 `#25215F` 深色底上。
   - 不要在白底或深蓝底上用 `#EC1A24` 写小号段落正文。红底白字仅用于字号至少 `14 pt`（`19 px`）的粗体按钮标签。

## 4. 安装与软件注意事项

1. **Windows 10/11：**打开字族文件夹，全选 `.ttf`，右键选择**为所有用户安装**（若选项隐藏，先点“显示更多选项”）。先移除同名字族的旧版可变字体，避免出现重复字族。
2. **macOS：**在字族文件夹中选中 `.ttf`，用**字体册（Font Book）**打开并选择“安装字体”。
3. **Canva：**如果帐号字体列表中有相应字族，选择核准字族名称。如 Brand Kit 支持上传字体，可上传本目录静态 `.ttf` 文件。
4. **Premiere Pro / After Effects / DaVinci Resolve / CapCut：**将字体安装到系统后重启剪辑软件。`.prproj`、`.fig` 等源文件应引用本库的核准字族。
5. **印刷交付（`_PRINT.pdf`）：**将 A3/A4/易拉宝最终 PDF 交给外部印刷厂前，把文字转曲，以免缺字或重新排版。

## 5. 锁定电脑的临时替代字体

若学校机房电脑无法安装本字体库，可临时使用下表中的替代字体。它们**没有收录在本目录**，也不属于日常设计标准。

| 核准字族 | 临时替代字体 |
| :--- | :--- |
| **Montserrat** | `Poppins` / `Outfit` |
| **Inter** | `Plus Jakarta Sans` / `Arial` |
| **Noto Sans SC** | `Microsoft YaHei（微软雅黑）`（Windows）/ `PingFang SC（苹方）`（macOS） |
| **JetBrains Mono** | `Roboto Mono` / `Consolas` |
| **Cinzel** | `Copperplate` |

这些仅为系统或网络服务提供的替代方案；不得把相应字体文件复制到此共享目录。

## 6. 字体来源与静态字重处理

本目录仅分发静态 TTF。字体来源和处理方式如下：

| 字族 | 来源 | 本目录处理方式 |
| :--- | :--- | :--- |
| Montserrat | [Google Fonts，固定提交 `97b86ff6f36da243cc5de16185f9e82eebec2970`](https://github.com/google/fonts/tree/97b86ff6f36da243cc5de16185f9e82eebec2970/ofl/montserrat) | 上游目录提供可变字体母版，没有 `static/` 子目录。本库从官方正体和斜体母版生成指定字重，并统一静态样式名称。 |
| Inter | [rsms/inter v4.1](https://github.com/rsms/inter/releases/tag/v4.1) | 从 `extras/ttf/` 提取 8 个标准静态 TTF；不含 `InterVariable` 和 `InterDisplay`。 |
| Noto Sans SC | [Google Fonts，固定提交 `97b86ff6f36da243cc5de16185f9e82eebec2970`](https://github.com/google/fonts/tree/97b86ff6f36da243cc5de16185f9e82eebec2970/ofl/notosanssc) | 上游目录提供可变字体母版，没有 `static/` 子目录。本库从官方母版生成 400–800 字重，并统一静态样式名称。 |
| JetBrains Mono | [JetBrains/JetBrainsMono v2.304](https://github.com/JetBrains/JetBrainsMono/releases/tag/v2.304) | 从 `fonts/ttf/` 提取 7 个标准静态 TTF；不含可变字体或 `JetBrainsMonoNL`。 |
| Cinzel | [Google Fonts，固定提交 `97b86ff6f36da243cc5de16185f9e82eebec2970`](https://github.com/google/fonts/tree/97b86ff6f36da243cc5de16185f9e82eebec2970/ofl/cinzel) | 上游目录提供可变字体母版，没有 `static/` 子目录。本库从官方母版生成 400、600、700 字重，并统一静态样式名称。 |

Google Fonts 静态实例由 FontTools `4.69.1` 生成。每个字族目录均保留对应的 `OFL.txt` 或 `LICENSE.txt`；字体元数据和许可证文本均予以保留。使用和再分发须遵守各字族的 OFL-1.1 条款。
