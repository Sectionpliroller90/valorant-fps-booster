<div align="center">

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Valorant FPS 提升工具 —— FPS Booster for Valorant 通过优化设置把平均帧数从 312 提高到 388">
</a>

<h1>Valorant FPS Booster —— 免费的 Valorant 帧数提升与设置优化工具</h1>

<p>
<b>FPS Booster for Valorant</b> 是一款适用于 Windows 10 和 11 的免费开源 Valorant FPS 提升工具：它会应用<b>帧数最高的 Valorant 最佳设置</b>，调整几项 Windows 选项，帮你<b>解决掉帧、卡顿和输入延迟</b>。<br>
每一项改动都会列出来，用内置基准测试衡量效果，并且一键即可撤销。它从不触碰游戏进程。
</p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2c2c31?style=flat-square&labelColor=141417" alt="MIT 许可证"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2c2c31?style=flat-square&labelColor=141417" alt="Windows 10 和 Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <b>简体中文</b> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">版本发布</a> ·
<a href="#features">功能</a> ·
<a href="#download-and-install">安装</a> ·
<a href="#comparison">对比</a> ·
<a href="#anti-cheat-and-vanguard">反作弊</a> ·
<a href="#faq">常见问题</a>
</p>

<img src="assets/gifs/valorant-fps-boost-demo.gif" width="92%" alt="Valorant 提高 FPS 演示：点击 Optimize 后应用 14 项设置，平均帧数从 312 提高到 388">

</div>

---

<a id="at-a-glance"></a>
## 一览

| **这是什么** | 一款 Windows 应用：写入帧数最高的 Valorant 最佳设置，调整几项 Windows 选项，并用内置基准测试衡量效果 |
|---|---|
| **价格** | 免费。无广告、无需账号、没有付费版、没有遥测 |
| **许可证** | MIT（开源） |
| **平台** | Windows 10（22H2）和 Windows 11，64 位 · 通过 Riot Client 安装的 Valorant · NVIDIA、AMD 和 Intel 显卡 |
| **主要功能** | 一键优化，提供 Competitive、Balanced 和 Custom 三种配置 · 14 项调整，每项都显示原值和新值 · 60 秒基准测试（平均帧数、1% low、PC 延迟、卡顿次数） · 还原点 |
| **会改什么 / 绝不碰什么** | 只修改 `GameUserSettings.ini`、游戏启动项和 Windows 设置。绝不注入代码、不读写游戏内存、不挂钩图形 API、不显示游戏内覆盖层，也不修改游戏文件或 Vanguard |
| **反作弊** | 它做的每一件事，你都可以在游戏菜单和 Windows 设置里手动完成，而且你玩游戏时它什么都不做。任何第三方工具都无法代表 Riot Games 作出任何承诺，本工具也不作承诺 |
| **可替代** | YouTube / Reddit 上的手动设置教程、Razer Cortex、Hone、付费“FPS 加速器” |
| **版本** | 1.0.0 |

<a id="table-of-contents"></a>
## 目录

- [它能做什么](#what-it-does)
- [功能](#features)
- [截图](#screenshots)
- [下载与安装](#download-and-install)
- [快速上手](#quick-start)
- [对比](#comparison)
- [使用场景](#use-cases)
- [反作弊与 Vanguard](#anti-cheat-and-vanguard)
- [还原与备份](#restore-and-backup)
- [常见问题](#faq)
- [路线图](#roadmap)
- [技术栈](#built-with)
- [参与贡献](#contributing)
- [许可证与免责声明](#license-and-disclaimer)

<a id="what-it-does"></a>
## 它能做什么

FPS Booster for Valorant 做的事情和一份靠谱的设置教程让你做的一样，只是集中在一个地方完成，而且随时可以退回去：

- **把帧数最高的 Valorant 最佳设置写入**游戏自己的 `GameUserSettings.ini`：材质和细节调低、关闭特效、NVIDIA Reflex 开启 + 加速（On + Boost）、限制帧数、全屏、原始输入缓冲（raw input buffer）。
- **调整几项对游戏有影响的 Windows 选项**：电源计划、硬件加速 GPU 计划、游戏模式、按应用设置的 GPU 首选项、后台录制。关闭游戏后它们会自动恢复。
- **用 60 秒基准测试衡量效果**：优化前后的平均帧数、1% low、PC 延迟和卡顿次数。
- **每次改动前都会创建还原点**，你随时都能回到原来的设置。

在测试电脑上（RTX 4060 · Ryzen 5 7600 · 240 Hz 显示器，Competitive 配置）：

| | 默认设置 | 优化后 |
|---|---:|---:|
| 平均帧数 | 312 | **388** |
| 1% low 帧数 | 171 | **236** |
| PC 延迟 | 9.8 ms | **6.3 ms** |
| 60 秒内卡顿次数 | 14 | **0** |

你的数字会不一样。优化前后各跑一次基准测试，就能看到它在你电脑上的实际效果。

它免费、无广告、无需账号，也不会把任何数据发送到任何地方。

<a id="features"></a>
## 功能

<table>
<tr>
<td width="50%"><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="Valorant FPS 提升工具主界面，显示平均帧数、1% low、PC 延迟和优化项列表"></td>
<td width="50%">

### 一键优化

选择一个配置，点击 **Optimize**。应用会先列出即将修改的每一项选项，然后应用这些设置，并把优化前后的数字并排展示：平均帧数、1% low、PC 延迟和卡顿次数。图表中，默认设置的测试显示为灰色，优化后的测试显示为彩色。

</td>
</tr>
<tr>
<td width="50%">

### 带 1% low 和 PC 延迟的基准测试

平均帧数会掩盖你真正能感觉到的掉帧。基准测试会用 PresentMon 记录 60 秒靶场或死斗（Deathmatch）对局，并在平均帧数旁边给出 **1% low 帧数、PC 延迟和卡顿次数**。每次测试都会保存在历史记录里，方便你在自己的电脑上比较默认设置、Balanced 和 Competitive。

</td>
<td width="50%"><img src="assets/gifs/valorant-benchmark.gif" width="100%" alt="Valorant 帧数基准测试正在记录 60 秒测试，帧数曲线逐步绘出，测试结果加入历史记录"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="Valorant 最佳设置和 Windows 选项的完整列表，带开关，并显示每一项的原值和新值"></td>
<td width="50%">

### 每项调整都有说明

Tweaks 标签页把全部 14 项选项分成三组：游戏内、Windows 和网络。每一项都会说明作用，并显示原值和新值，例如 *Medium, MSAA 4x → Low, MSAA 2x*。不想要的项可以直接关掉，其余的照常生效。

</td>
</tr>
<tr>
<td width="50%">

### 配置：Competitive、Balanced、Custom

**Competitive** 追求最高帧数和最低输入延迟。**Balanced** 让纹理和抗锯齿高一档，基本不动 Windows。**Custom** 是你自己的组合。每个配置都会显示它在你电脑上跑出的数字。

</td>
<td width="50%"><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="Valorant 设置配置 Competitive、Balanced 和 Custom 在帧数、1% low 和延迟上的对比"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/restore-valorant-settings.gif" width="100%" alt="从还原点恢复 Valorant 设置，每个值依次改回原值"></td>
<td width="50%">

### 还原点

每次改动前都会创建一个还原点，其中保存了 `GameUserSettings.ini` 的完整副本，以及被修改过的 Windows 选项的原值。选择一个还原点，查看将要恢复的项目清单，然后点击 **Restore this point**。你的原始设置会一直保留，直到你手动删除。

</td>
</tr>
<tr>
<td width="50%">

### 从设计上保证安全

应用只修改游戏的设置文件、游戏启动项和 Windows 设置。它不注入任何东西，不读写游戏内存，也不修改游戏文件或 Vanguard。详见[反作弊与 Vanguard](#anti-cheat-and-vanguard)。

</td>
<td width="50%"><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="FPS Booster 设置页，显示 Valorant 配置文件路径以及应用绝不会做的事"></td>
</tr>
</table>

<a id="screenshots"></a>
## 截图

<table>
<tr>
<td><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="Valorant FPS 提升工具的优化界面"></td>
<td><img src="assets/screenshots/benchmark-valorant-fps.png" width="100%" alt="Valorant 帧数基准测试及测试历史"></td>
</tr>
<tr>
<td><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="带开关的 Valorant 最佳设置列表"></td>
<td><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="Competitive、Balanced 和 Custom 配置"></td>
</tr>
<tr>
<td><img src="assets/screenshots/restore-points-backup.png" width="100%" alt="Valorant 设置的还原点"></td>
<td><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="应用设置与配置文件位置"></td>
</tr>
</table>

<a id="download-and-install"></a>
## 下载与安装

| 安装包 | 文件 | 说明 |
|---|---|---|
| 安装程序 | [`FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe) | 推荐。已签名，支持自动更新。 |
| 便携版 | [`FPS-Booster-for-Valorant-1.0.0-portable-x64.zip`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/FPS-Booster-for-Valorant-1.0.0-portable-x64.zip) | 解压即用。设置保存在 exe 旁边。 |
| winget | `winget install Sectionpliroller90.FPSBoosterForValorant` | 软件包审核通过后可用。 |
| Scoop | `scoop install valorant-fps-booster` | Extras bucket，软件包审核通过后可用。 |

每个版本都附带 `SHA256SUMS.txt`。请只从 [GitHub Releases](https://github.com/Sectionpliroller90/valorant-fps-booster/releases) 下载。

**系统要求：** Windows 10（22H2）或 Windows 11，64 位 · 通过 Riot Client 安装的 Valorant · 约 60 MB 磁盘空间。NVIDIA Reflex 相关选项需要 NVIDIA 显卡；在 AMD 和 Intel 显卡上会自动跳过这些选项。

<a id="quick-start"></a>
## 快速上手

1. **关闭 Valorant**，打开 FPS Booster for Valorant。它会自动找到游戏和配置文件。
2. 可选：在 **Benchmark** 标签页用默认设置跑一次测试（在靶场里跑 60 秒）。
3. 选择 **Competitive** 或 **Balanced**，点击 **Optimize**。再跑一次基准测试进行对比。

改主意了？点 **Restore** 就能恢复你之前的设置。

<a id="comparison"></a>
## 对比

FPS Booster for Valorant 与 Valorant 提高 FPS 的常见方法对比。其他产品的信息截至 v1.0.0，依据其公开页面整理；如有错误，欢迎提交 [issue](https://github.com/Sectionpliroller90/valorant-fps-booster/issues) 指正。

| | FPS Booster for Valorant | YouTube / Reddit 手动教程 | 通用付费“FPS 加速器” | Razer Cortex | Hone |
|---|---|---|---|---|---|
| 价格 | 免费 | 免费 | 通常需要订阅 | 免费 | 有免费版，也有付费套餐 |
| 开源 | 是（MIT） | 不适用 | 通常不是 | 否 | 否 |
| 需要账号 | 否 | 否 | 通常需要 | 部分功能需要 Razer ID | 是 |
| Valorant 游戏内设置 | 是，写入游戏配置文件 | 是，需手动修改 | 很少 | 否，是通用游戏加速器 | 部分针对特定游戏的选项 |
| Windows 选项 | 6 项，逐项列出 | 取决于教程 | 很多，常常是修改注册表 | 是，在游戏运行时 | 是，很多 |
| 显示原值和新值 | 是 | 得自己记下来 | 很少 | 部分 | 部分 |
| 恢复原始设置 | 是，通过还原点 | 手动恢复 | 不一定 | 游戏关闭时恢复 | 不一定 |
| 内置基准测试（含 1% low 和延迟） | 是 | 需要另外的工具 | 不一定 | 帧数计数器 | 不一定 |
| 游戏更新后的处理 | 更新后重新检查设置 | 教程会过时 | 不一定 | 不适用 | 不一定 |

简单来说：如果你想要一款**免费的 Valorant FPS 提升工具**，它只做一份严谨的手动教程会让你做的事，展示每一项改动，并允许你随时撤销，那么这款应用正是为此而做的。如果你想要一款适用于多款游戏的通用加速器，Razer Cortex 或 Hone 可能更适合你。

<a id="use-cases"></a>
## 使用场景

### 中端电脑提升 Valorant 帧数
先用 Competitive 配置，再跑一次基准测试。在测试电脑上，平均帧数从 312 提高到 388，1% low 从 171 提高到 236。

### 解决 Valorant 掉帧
突然掉帧通常来自特效、后台应用、Windows 节能设置，或者游戏更新后的着色器卡顿。应用会关闭开销大的特效，只在游戏运行期间切换电源计划，还可以暂停后台应用。基准测试会统计卡顿次数，让你看清掉帧是否已经消失。

### 解决 Valorant 卡顿
卡顿看的是帧生成时间，而不是平均帧数。把帧数上限设得比不限帧时的平均值略低、使用独占全屏、开启硬件加速 GPU 计划，都能让帧间隔更稳定。在基准测试里要看 1% low 和卡顿次数，不要只看平均值。

### 低配电脑提高 Valorant 帧数
Valorant 主要吃 CPU。在老 CPU 和笔记本上，Competitive 配置加上 *Pause background apps* 能腾出最多的余量。笔记本请插上电源：用电池时电源计划帮不上忙。

### Valorant 输入延迟
NVIDIA Reflex 开启 + 加速（On + Boost）、原始输入缓冲、全屏以及合理的帧数上限都能降低 PC 延迟。在测试电脑上，延迟从 9.8 ms 降到了 6.3 ms。

### 竞技对战用的 Valorant 最佳设置
以 Competitive 配置为起点，如果你更喜欢清晰一些的画面，再到 Tweaks 标签页里单独切换某几项。每个选项都会显示原值和新值。

<a id="anti-cheat-and-vanguard"></a>
## 反作弊与 Vanguard

Valorant 使用 Riot Vanguard 反作弊。FPS Booster for Valorant 的设计原则是：不做任何需要 Vanguard 去关注的事情。

- 它**只修改**游戏的设置文件（`GameUserSettings.ini`）、游戏启动项和 Windows 设置。
- 它**不会**注入代码、读写游戏内存、挂钩图形 API、在游戏内显示覆盖层，也不会修改游戏文件或 Vanguard。
- 它在游戏启动**之前**写入设置。你玩游戏期间，它不会对游戏做任何操作。
- 基准测试通过 PresentMon 读取帧时间，PresentMon 使用的是 Windows 事件跟踪，和许多常见的帧数计数器方式相同。

它做的每一件事，你都可以自己在游戏菜单和 Windows 设置里完成。话虽如此，任何第三方工具都无法代表 Riot Games 作出任何承诺。关于封号问题的坦诚回答，请看[常见问题](#faq)。

<a id="restore-and-backup"></a>
## 还原与备份

- **每次改动前都有还原点。** 其中包含 `GameUserSettings.ini` 的完整副本，以及每一项被修改的 Windows 选项的原值。
- **原始设置会被保留**，从第一次运行起一直保存，直到你手动删除。
- Optimize 标签页上的 **Restore** 会撤销一步；Restore 标签页可以让你选择任意还原点，并准确显示哪些值会被改回。
- **Windows 选项会在 Valorant 关闭时自动恢复**（可以在设置中关闭此功能）。硬件加速 GPU 计划无论开启还是关闭，都需要重启才能生效。
- 还原点保存在 `%LOCALAPPDATA%\FPS Booster for Valorant\restore`。你可以把某个还原点导出为文件。

游戏自己的配置文件位于：

```
%LOCALAPPDATA%\VALORANT\Saved\Config\<id>\Windows\GameUserSettings.ini
```

`<id>` 是每个 Riot 账号对应的文件夹。应用会自动找到它；如果有多个，会询问你用哪一个。

<a id="faq"></a>
## 常见问题

<details>
<summary><b>这款 Valorant FPS 提升工具真的免费吗？</b></summary>

是的。它免费且开源，采用 MIT 许可证。无广告、无需账号、没有付费版、没有遥测。
</details>

<details>
<summary><b>在 Valorant 里用 FPS 提升工具会被封号吗？</b></summary>

我们预计它不会导致你被封号，但任何工具都无法代表 Riot Games 或 Vanguard 作出任何承诺，我们也不作承诺。这款应用只做你手动也能做的事：修改游戏的设置文件、启动项和 Windows 设置。没有任何操作会触碰游戏进程：不注入、不访问内存、不修改游戏文件、没有覆盖层。对任何声称能“100% 避免封号”的工具都要保持警惕。
</details>

<details>
<summary><b>怎么解决 Valorant 掉帧和卡顿？</b></summary>

关闭开销大的特效（泛光、扭曲、阴影），把帧数上限设得比不限帧时的平均值略低一点，使用全屏，开启硬件加速 GPU 计划，并且别让后台应用在你玩游戏时更新。Competitive 配置会把这些全部做好。然后在基准测试里查看 1% low 和卡顿次数。
</details>

<details>
<summary><b>帧数最高的 Valorant 最佳设置是什么？</b></summary>

材质、纹理和细节质量设为 Low，MSAA 2x 或关闭，关闭泛光、扭曲、暗角和阴影，NVIDIA Reflex 开启 + 加速（On + Boost），全屏并关闭垂直同步（V-Sync），开启原始输入缓冲，并设置帧数上限。Tweaks 标签页会逐项显示这些设置的原值和新值。
</details>

<details>
<summary><b>低配电脑或笔记本也有用吗？</b></summary>

通常有用，因为 Valorant 吃 CPU，而这款应用能同时减轻游戏和 Windows 的负担。提升幅度取决于你的硬件，所以请在优化前后各跑一次基准测试。笔记本请插上电源使用。
</details>

<details>
<summary><b>它能降低 Valorant 的输入延迟吗？</b></summary>

能，主要通过 NVIDIA Reflex 开启 + 加速（On + Boost）、原始输入缓冲、全屏和帧数上限实现。基准测试会显示 PC 延迟，方便你自己确认。在测试电脑上，延迟从 9.8 ms 降到了 6.3 ms。
</details>

<details>
<summary><b>怎样撤销所有改动？</b></summary>

在 Optimize 标签页点击 **Restore**，或者打开 Restore 标签页并选择 **Original settings**。卸载应用时也会提示你是否恢复原始设置。
</details>

<details>
<summary><b>支持 AMD 或 Intel 显卡吗？</b></summary>

支持。在 AMD 和 Intel 显卡上会跳过 NVIDIA Reflex 相关选项，其他功能完全一样。应用不会修改显卡驱动设置。
</details>

<details>
<summary><b>Valorant 更新后设置会被重置吗？</b></summary>

有时会：游戏更新可能会重置部分选项。开启 *Re-apply after game updates* 后，应用会在更新后检查配置文件，把你的设置重新写回去，并告诉你哪些项被重置过。
</details>

<details>
<summary><b>我玩游戏时它会在后台运行吗？</b></summary>

不会。设置在游戏启动前就已写入。Valorant 运行期间，应用只是等待游戏关闭，以便把 Windows 选项恢复原样。
</details>

<a id="roadmap"></a>
## 路线图

- [x] Competitive、Balanced 和 Custom 配置
- [x] 带 1% low、PC 延迟和卡顿统计的基准测试
- [x] 带完整配置备份的还原点
- [ ] 为多个 Riot 账号分别保存配置
- [ ] 将配置导出为文件并分享
- [ ] 更多语言（欢迎帮忙，详见 [CONTRIBUTING.md](CONTRIBUTING.md)）

<a id="built-with"></a>
## 技术栈

![Tauri](https://img.shields.io/badge/Tauri-2-2c2c31?style=flat-square&labelColor=141417)
![Rust](https://img.shields.io/badge/Rust-stable-2c2c31?style=flat-square&labelColor=141417)
![TypeScript](https://img.shields.io/badge/TypeScript-5-2c2c31?style=flat-square&labelColor=141417)
![PresentMon](https://img.shields.io/badge/PresentMon-frame%20times-2c2c31?style=flat-square&labelColor=141417)

<a id="contributing"></a>
## 参与贡献

欢迎提交 Bug 报告、翻译和 Pull Request。请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 和 [good first issues](https://github.com/Sectionpliroller90/valorant-fps-booster/labels/good%20first%20issue)。安全问题请参阅 [SECURITY.md](SECURITY.md)。

[![Star 历史图表](https://api.star-history.com/svg?repos=Sectionpliroller90/valorant-fps-booster&type=Date&theme=dark)](https://star-history.com/#Sectionpliroller90/valorant-fps-booster&Date)

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=Sectionpliroller90/valorant-fps-booster" alt="FPS Booster for Valorant 的贡献者"></a>

<a id="license-and-disclaimer"></a>
## 许可证与免责声明

[MIT](LICENSE)。使用风险自负；每一项改动都可以通过还原点撤销。

本 README 中的帧数是在一台电脑上（RTX 4060 · Ryzen 5 7600 · 240 Hz）测得的，仅作示例，不构成任何承诺。

**Not affiliated with or endorsed by Riot Games. Valorant is a trademark of Riot Games, Inc.**

**本项目与 Riot Games 无关，也未获得 Riot Games 的认可或背书。Valorant 是 Riot Games, Inc. 的商标。**

---

<div align="center">

如果 FPS Booster for Valorant 帮到了你，请给仓库点个 Star，让更多玩家能找到它。

<sub>关键词：Valorant 提高 FPS · Valorant 掉帧怎么办 · Valorant 最佳设置 · Valorant 画质设置 · Valorant 卡顿解决 · 低配电脑 Valorant 提高帧数 · Valorant 输入延迟 · 瓦罗兰特 帧数优化 · 免费开源 FPS 优化工具 · valorant fps booster free</sub>

</div>
