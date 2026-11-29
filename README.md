# Blue Protocol 简体中文汉化补丁 (BPTranslateFiles - Simplified Chinese)

本项目是针对 Blue Protocol 客户端与服务端制作的简体中文本地化版本，旨在为玩家提供自然、地道的简体中文剧情与文本体验。

本项目的本地化工作直接基于日文原版文本进行翻译与精校，使用了GPT5.5、Opus4.8、Grok4.6、Gemini4 Argon、Opus5.5进行翻译，校对。

## 📜 授权与使用条款 (License & Terms of Use)

本项目采用**仅限个人使用许可**（详见 [LICENSE](./LICENSE)），**保留所有权利（All Rights Reserved）**：

* **允许**：玩家个人非商业用途下，从本仓库手动下载并安装到本地游戏中使用。
* **禁止**（未经作者书面许可）：
  * 在任何**第三方启动器、管理器、整合包或工具**中内置打包、镜像托管、代理分发，或通过直链 / API / 脚本**自动下载与一键集成**本汉化包；
  * 二次上传搬运、修改/提取译文后重新发布，或用于任何商业/收费用途。

> **License Notice (EN):** Copyright © 2026 epstomai. All Rights Reserved. Personal, non-commercial manual installation by individual players only. **Third-party launchers, mod managers, downloaders, and repacks are strictly prohibited** from bundling, mirroring, redistributing, or auto-fetching this patch without prior written permission. See [LICENSE](./LICENSE) for details.

## 致谢 (Acknowledgements)

特别感谢以下项目和作者在技术架构上的支持：
* **[mountaindewritos/BPTranslateFiles](https://github.com/mountaindewritos/BPTranslateFiles/)**：本项目参考了其补丁的打包架构与目录结构（如挂载注入文件）。
* **Dewritos & mce & Team Blast**：感谢他们在解包/打包及服务器补丁挂载技术上提供的杰出方案。
* 字库按原版三套日文风格分脸替换，均可商用再分发：
  **[ButTaiwan/源泉圆体 GenSenRounded](https://github.com/ButTaiwan/gensen-font)**（主 UI / 对话圆体，SIL OFL）、
  **[狮尾四季春加糖 Swei Spring Sugar](https://github.com/max32002/swei-spring)**（标题/按钮，SIL OFL）、
  **[Noto Sans SC](https://github.com/notofonts/noto-cjk)** / 思源黑体（正文角黑 wght 415 + 字面放大，SIL OFL）。

---

## 📂 补丁包结构

* `client-patch/`：客户端汉化补丁。
  * `Binaries/Win64/dinput8.dll`：绕过客户端签名校验的 DLL（**必需**，否则带 `.pak` 进游戏会闪退）。
  * `Content/Paks/~mods/DStars_zh-cn_9_P.pak`（+同名 `.sig`，**缺 `.sig` 进游戏会闪退**）：**单一汉化包**，整合了：
    * UI / 武器等客户端核心资产文本；
    * **简中字库**（主 UI 源泉圆体 / 标题狮尾四季春加糖 / 正文 Noto 黑体 415，解决简体专用字不显示 + 文字下沉）；
    * **地图 / 区域 / 传送点 / NPC名 文本表补全**（修复大量 blank / `NotFoundZoneName`）；
    * **设置 / 系统消息 文本表补全**（修复设置菜单 blank）。
  * `optional/`：**可选 mod**（非汉化，`deploy.bat` 不会自动安装，按需手动启用，见文末）。
* `server-patch/`：服务端汉化补丁（master-data）：`texts.json`（部署到 `Binaries/Win64/`，用于注入 master-data 汉化文本）。
* `tools/`：维护者用的构建工具（见文末）。
* `deploy.bat`：一键部署向导。
* `restore_jp.bat`：**一键还原日文**（卸载汉化：移除汉化包+`.sig` 与 `texts.json`，恢复日文）。

---

## 🚀 安装与使用指南

### 使用一键部署工具
* 请先**完整解压整个补丁包**，并保持 `deploy.bat`、`deploy.ps1`、`client-patch/`、`server-patch/` 的相对位置不变。
* 推荐直接双击根目录下的 **`deploy.bat`**。脚本会自动定位游戏、检查补丁文件和 `.pak`/`.sig` 配对，并验证复制结果；如无法自动定位，也可把游戏目录或 `BLUEPROTOCOL-Win64-Shipping.exe` 拖到 `deploy.bat` 上运行。
* 游戏目录需要管理员权限时，脚本会自动弹出 Windows 权限确认；会复制 dinput8.dll 和 `~mods` 内全部 `.pak`/`.sig`。
* 想**还原日文 / 卸载汉化**：双击 **`restore_jp.bat`**，按提示移除三个汉化包+`.sig` 与 `texts.json`（保留无害的 dinput8.dll，可手删，重装汉化时仍需）。

### 手动安装说明

#### 1. 客户端补丁安装
1. 将 `client-patch/Binaries/Win64/dinput8.dll` 复制到你的游戏安装目录：
   `...\BLUEPROTOCOL\BLUEPROTOCOL\Binaries\Win64\`
2. 将 `client-patch/Content/Paks/~mods` 文件夹复制到你的游戏安装目录：
   `...\BLUEPROTOCOL\BLUEPROTOCOL\Content\Paks\`
   *(若已有 `~mods` 文件夹，把里面**所有 `.pak` 和同名 `.sig`**一起放入)*

> ⚠️ **每个 `.pak` 都必须有同名 `.sig`**。`.sig` 内容不会被校验（dinput8.dll 已绕过签名内容校验），
> 但引擎要求 `.sig` 文件存在才会挂载该 `.pak`。任意一个有效的 564B `.sig` 改成对应包名即可。

#### 2. 服务端补丁安装（master-data）
* 将 `server-patch/texts.json` 复制到游戏 `...\BLUEPROTOCOL\BLUEPROTOCOL\Binaries\Win64\`（用于注入 master-data 汉化文本）；
  若用其他本地 Patcher，可把 `server-patch` 文件夹放在 patcher 工具同级目录。
  *(`deploy.bat` 已自动完成此步)*

#### 3. 可选 mod（按需安装，**非汉化**）
`client-patch/optional/` 下的 mod **不随 `deploy.bat` 自动安装**。想用就把对应 `.pak` + 同名 `.sig` 手动复制进游戏 `~mods`（与汉化包同目录）；不想用就不放，也可随时删除。

* `DStars_skipintro_zh-cn_9_P.pak`：**跳过开场动画** —— 启动游戏跳过片头 LOGO/过场，直接进入。

---

## 🆕 本次更新内容

### 1. 简中字库（字体）
原版 UI 用三套日文 CJK 字体（Fontworks Seurat 丸ゴ / Skip 标题软方 / UDKakugo 角ゴ），
**简体专用字（们/这/说/电/开/戏…）没有字形，直接不显示**；直接换字体又会因竖直度量不同导致
**文字在按钮里下沉、被裁切**。本补丁按风格分脸替换，并把竖直度量对齐各原字体：
主 UI / 对话 → **源泉圆体**，标题/按钮 → **狮尾四季春加糖 Bold**，正文角黑 → **Noto/思源黑体 wght 415**（字面放大贴原版间距）。
三张脸裁到 GB2312+JIS+假名+拉丁，字库从约 51MB 降到约 15MB。
重建工具与全部要点见 `tools/replace_font.py`。

### 2. 地图/区域/NPC/提示等文本补全（修 blank）
**根因**：旧版大量地图名、传送点、NPC 名显示空白或 `Warning:NotFoundZoneName` —— 是因为汉化包把这些
`SBTextTableAsset` 打包成了"只含已译条目"的**残缺版**（丢了 40%~65% 条目），引擎按 ID 查不到就显示空。
（原版与英文包都没有此问题，它们保留了完整条目。）本补丁把
`LocationName / ZoneName / ZoneShortName / WarpPointName / CharacterName / LoadingTips /
AdventureBoard / TutorialHelp / LibraryEnemyDesc / InteractNotice / MyCharacterMenu` 等表
**用官方完整表打底 + 并入译文**重建，blank 全部消除。

### 3. 修复启动时的 Translation patch / Error 误报
修复 `dinput8.dll` 第二阶段兼容扫描误判失败后弹窗的问题。必要的第一阶段补丁及其真实失败提示仍然保留，
正常启动时不再出现对游戏和汉化没有实际影响的 `Translation patch: Error` 弹窗。

---

## 🛠 维护者：构建工具与注意事项

### 字体替换 `tools/replace_font.py`
重建简中字库包：先用 repak+AES 把 3 个原始字体脸抽到 `tools/orig/`，源字体放 `tools/src/`
（源泉圆体 Medium / 狮尾四季春加糖 Bold / Noto Sans SC），然后
`python tools/replace_font.py [--deploy <游戏~mods目录>]`。
独立包文件名必须排在 `DStars_zh-cn_9_P.pak` 之后（默认 `DStars_zh-cn_fonts_9_P.pak`），否则会被主包旧字库盖住。
脚本头部记录了全部踩坑要点（务必读）：`.ufont` 整文件读取、下沉真凶是 `head.yMax/yMin`、
CFF 字体保存须 `recalcBBoxes=False`、每包须配 `.sig`。

### ⚠️ 打文本表包的铁律（避免再出 blank）
**必须从"官方完整表"出发、就地把日文替换成中文重建表，绝不能"导出已译条目再打包"**
（那样会丢未译条目 → 引擎查不到 → blank / NotFound）。做法：repak 抽官方完整 `.uasset/.uexp` →
并入已有译文 → **二进制原地等长替换**（中文≤日文则补空格，更长则暂留日文；**关键：保持 uexp 字节数不变**，
否则破坏 `SBTextTableAsset` 结构、游戏不认——UAssetAPI `fromjson` 会改坏此类资产，务必避开）→ 打包。

**确需改变长度时**（如职业名「元素法师」比原槽位长），改完 `.uexp` 后必须同步 `.uasset` 导出表的 `SerialSize`
与 `BulkDataStartOffset`，否则启动报 `Serial size mismatch: Got X, Expected Y` 直接退出：
```
python tools/pak_guard.py fix <解包目录>     # 按 .uexp 实际长度改写 .uasset
python tools/pak_guard.py check <pak或目录>  # 打包后复查，有问题返回非 0
```
仓库的 pre-commit 钩子会对暂存的 `.pak` 跑 `check`，不通过拒绝提交。
> 译名风格：有词义意译，纯造名才音译且挑顺口的字、不加间隔号。

---

## Screenshots
<img width="1168" height="342" alt="G2TBY8MF)SP 6OCR IWB%19" src="https://github.com/user-attachments/assets/4cae0cb7-7c96-426e-b365-e686f6e150a5" />
<img width="1171" height="943" alt="CM4 _A~FDLYM_E27IAZ_`_6" src="https://github.com/user-attachments/assets/37c04681-544f-47a8-92c8-d23cf0f6f2be" />
