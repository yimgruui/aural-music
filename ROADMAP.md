# Aural Music roadmap and feature status

This page distinguishes the current preview from possible future work. A concept image or roadmap item is not a feature commitment, delivery date, or promise of hardware compatibility.

## Available in the current v1 preview

| Area | Current status |
|---|---|
| Local music | SAF file/tree access, indexing, browsing and local playback are implemented. A provider that does not allow sibling enumeration may require manual lyric association. |
| SMB | SMB 2/3 profile setup, folder browsing, library scan and streaming are implemented. SMB1 is not supported. Retail NAS model/dialect qualification is still open. |
| WebDAV | HTTPS WebDAV profile setup, folder browsing, scan, range reads and streaming are implemented. Automated tests use fixtures; no retail WebDAV server has been qualified. |
| Library | Room-backed index, search, artist/album/folder views, sorting, favorites, recent items, paged queries and scan cancellation are implemented. The product cap is 10,000 tracks. |
| Playback | A 10,000-item ordered queue, MediaSession controls, repeat/shuffle, seek snapshots and process recovery are implemented. A host-orchestrated test restores all 10,000 items. |
| Lyrics | LRC and enhanced LRC, supported common text encodings, sidecar association and manual timing offset are implemented. ASS/TTML are not included. |
| Themes | Hi-Fi Classic and Modern Art have different library/player/lyrics layouts and themed submenus. Standard and large TV text are available. |
| Portable backup | Previewed whole-replacement JSON import/export covers settings, server profiles, descriptive roots, playlists, favorites, current queue/position and lyric offset. Passwords, SAF grants, scan index and playback history are excluded. The export is plaintext. |

## Possible future work — not implemented

| Concept | Status and prerequisite |
|---|---|
| Equalizer and advanced DSP | Not implemented. First measure actual device audio paths and capabilities, then assess whether processing can be reliable across target TVs and receivers. A device-advertised sample rate does not prove downstream DAC output. |
| Gapless playback and crossfade | Not implemented. Verify format/decoder transitions, buffering and seek behavior on the target Android TV devices before designing user controls. |
| Audio visualizer | Not implemented. Any future design must account for TV GPU/CPU load, playback stability, reduced motion and a clear off switch. |
| Art screensaver | Not implemented. Requires inactivity controls, dimming, movement and screen burn-in safeguards before any release. |
| Additional theme packs | Not implemented. More visual directions may be explored after the two included themes and large-text layouts pass physical TV review. Theme pricing and entitlement policy are undecided; there is no billing in the current preview. |
| Additional lyric formats or online search | ASS, TTML and online lyric lookup are not implemented. Add formats only after real samples, rendering requirements, attribution and privacy behavior are reviewed. |

The [guide page](PRODUCT_GUIDE.md) uses actual emulator captures for the current library, player, lyrics and appearance submenu; its final panel shows concepts explicitly marked “not implemented.” The images are not a release schedule or a device-qualification claim.

## Qualification gates

Before describing v1 as release-qualified, complete physical TV installation/upgrade and remote-only regression, real SMB/NAS and WebDAV tests, the 10,000-track first-scan (≤30 min) and unchanged-rescan (≤5 min) targets, backup recovery, qualified Android/device policy, and final dependency/license review. Emulator fixtures establish automated coverage only; they do not substitute for retail-device or retail-server results.


## 中文路线图

本页区分当前测试版能力与尚未实现的构想。渲染图不是交付承诺，也不代表设备兼容性验收。

### 当前测试版

| 模块 | 状态 |
|---|---|
| 本机音乐 | SAF 文件/目录授权、索引、浏览和本机播放已实现。某些存储提供方不允许枚举同级歌词时，需要手动关联。 |
| SMB | SMB 2/3 服务器资料、目录浏览、曲库扫描和流式播放已实现；不支持 SMB1。零售 NAS 型号与协商方言尚未实测认证。 |
| WebDAV | HTTPS WebDAV 资料、目录浏览、扫描、Range 读取与流式播放已实现；自动化使用测试服务器，尚无零售 WebDAV 产品验收。 |
| 曲库 | Room 索引、搜索、艺人/专辑/文件夹浏览、排序、收藏、最近播放、分页查询和扫描取消已实现；上限为 10,000 首。 |
| 播放 | 最多 10,000 项队列、媒体会话、循环/随机、播放位置快照和进程恢复已实现；自动化验证覆盖完整 10,000 项队列恢复。 |
| 歌词 | LRC、增强 LRC、常见编码、同目录匹配和手动同步偏移已实现；ASS/TTML 未包含。 |
| 主题 | Hi‑Fi Classic 与 Modern Art 使用不同曲库/播放/歌词布局；子菜单采用统一结构并跟随主题色；提供标准和大字显示。 |
| 备份恢复 | 预览后整体替换的 JSON 导入/导出可迁移设置、服务器资料、目录描述、歌单、收藏、当前队列/位置与歌词偏移。密码、本机 SAF 授权、扫描索引和播放历史不导出；JSON 明文。 |
| 语言 | 当前版本界面为中文。英文 UI 与自动跟随系统语言留待后续版本，当前测试版不包含。 |

### 未实现的未来构想

| 构想 | 状态与前置工作 |
|---|---|
| 均衡器与高级 DSP | 未实现。先测量目标电视、功放和实际音频路径，再评估跨设备可靠性；设备报告采样率不等于下游 DAC 格式。 |
| 无缝播放与淡入淡出 | 未实现。先在目标设备验证解码切换、缓存、定位和播放连续性。 |
| 音乐可视化 | 未实现。需要评估电视 GPU/CPU 负载、播放稳定性、减少动画选项和关闭入口。 |
| 艺术屏保 | 未实现。设计前必须包含闲置控制、降低亮度、动态变化和防静态烙印措施。 |
| 更多主题包 | 未实现。先让当前两主题及大字模式通过实体电视回归，再评估额外视觉方向；价格和授权模式未决定。 |
| 更多歌词格式/在线搜索 | ASS、TTML 和在线歌词搜索未实现；需先收集真实样本并审查显示、署名和隐私要求。 |

### 发布验收门槛

要宣称通过 v1 设备验收，仍需实体电视安装/原位升级与纯遥控回归、真实 SMB/NAS 和 WebDAV 测试、10,000 首首扫（≤30 分钟）及未变化重扫（≤5 分钟）、备份恢复验证、设备策略确认和最终依赖/许可证复核。模拟器与协议夹具只能证明对应自动化覆盖，不能替代电视或 NAS 实测。
