# 📜 族谱管理软件 — AI 智能家谱/族谱管理工具

🌐 **官方网站**: [https://familytree.design/zh/](https://familytree.design/zh/)

> **传承家族记忆 · 连接血脉亲情**  
> 融合 AI 技术的现代家谱/族谱管理桌面软件

[![GitHub release](https://img.shields.io/github/v/release/gongjurenzhangwei/family-tree-ai-app?style=flat&label=最新版本)](https://github.com/gongjurenzhangwei/family-tree-ai-app/releases)
[![Windows](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows)](https://github.com/gongjurenzhangwei/family-tree-ai-app/releases)
[![macOS](https://img.shields.io/badge/platform-macOS-000?logo=apple)](https://github.com/gongjurenzhangwei/family-tree-ai-app/releases)
[![Linux](https://img.shields.io/badge/platform-Linux-FCC624?logo=linux&logoColor=black)](https://github.com/gongjurenzhangwei/family-tree-ai-app/releases)

## 🖼️ 软件截图

![家族世系图谱](images/screenshot-family-tree.jpg) | ![AI 八字测算](images/screenshot-bazi.jpg)
:---: | :---:
**可视化家族树** | **AI 八字命理测算**

![遗传病风险分析](images/screenshot-genetic.jpg) | ![AI 智能起名](images/screenshot-naming.jpg)
:---: | :---:
**AI 遗传病风险分析** | **AI 智能起名**

---

## 📥 下载安装

### 全平台安装包

| 版本 | 平台 | 下载 |
|------|------|------|
| **v3.1.29** (最新) | 🪟 Windows (x64) | [⬇️ 下载 EXE](https://github.com/gongjurenzhangwei/family-tree-ai-app/releases/download/v3.1.29/family-tree-design-3.1.29-win-x64.exe) |
| **v3.1.29** | 🍎 macOS (Apple Silicon) | [⬇️ 下载 ZIP](https://github.com/gongjurenzhangwei/family-tree-ai-app/releases/download/v3.1.29/family-tree-design-3.1.29-mac-arm64.zip) |
| **v3.1.29** | 🍎 macOS (Intel) | [⬇️ 下载 DMG](https://github.com/gongjurenzhangwei/family-tree-ai-app/releases/download/v3.1.29/family-tree-design-3.1.29-mac-x64.dmg) |
| **v3.1.29** | 🐧 Linux (x86_64) | [⬇️ 下载 AppImage](https://github.com/gongjurenzhangwei/family-tree-ai-app/releases/download/v3.1.29/family-tree-design-3.1.29-linux-x86_64.AppImage) |

> 支持 Windows 10 / Windows 11、macOS（按芯片选择 Apple Silicon 或 Intel 版本）与主流 Linux 发行版。下载后按系统常规方式安装即可。完整性校验文件见 Release 页面 Assets 中的 `SHA256SUMS.txt`。

> v3.1.29 暂不提供 Android 安装包。Apple Silicon 用户请下载 ZIP，解压后运行应用。升级前请先在旧版本中导出备份。

---

## ✨ 功能特色

### 🌳 可视化家族树
- 自动生成**多代家族世系图谱**，清晰展示家族血脉传承
- 支持横向/纵向多种布局，交互式操作（拖拽、缩放、节点高亮）
- 支持**无限层级展开**，大族谱也能轻松驾驭

### 👤 成员档案管理
- 记录成员的**姓名、生卒日期、生平事迹、照片**等详细信息
- 支持**多配偶、过继、收养**等复杂家庭关系
- 可按**辈分、分支、居住地**等多种方式筛选查看

### 🤖 AI 八字命理测算
- 输入出生日期自动排盘，生成**八字四柱**命理分析
- AI 智能解读八字格局、五行喜忌、大运流年
- 结合**农历转换**（集成 lunar-javascript），精准推算

### 🧬 AI 遗传病风险分析
- 基于家族病史数据，AI 智能分析**遗传病风险**
- 支持遗传模式推断（常染色体显性/隐性、X连锁等）
- 为家族健康管理提供科学参考

### 🩸 AI 血型推断
- 根据父母血型，智能推断**后代可能血型及概率**
- 支持 ABO 血型系统 + Rh 血型系统
- 逆向推断：根据子女血型反推父母血型组合

### 📛 AI 智能起名
- 结合**八字五行**，AI 生成寓意美好的名字建议
- 支持**辈分用字**设定，符合族谱传统
- 提供名字寓意解释、音律分析、字形搭配评估

### 📅 纪念日日历与提醒
- 自动生成家族重要纪念日（生日、忌日、结婚纪念日等）
- 支持**农历/公历**双历显示
- 纪念日提醒功能，不再错过重要日子

### 🔢 亲威关系计算器
- 快速计算任意两位家族成员之间的**亲威关系**
- 自动生成关系称呼（如：堂叔伯、表舅、姑表兄等）
- 支持**传统九族五服**关系计算

### 🔒 数据安全与备份
- **数据本地存储**（基于 SQLite），无需联网，隐私无忧
- 支持**数据导入/导出/备份**，迁移方便
- 支持 **GitHub / WebDAV 云端备份**、每日或每周自动备份，以及数据库与多媒体文件一键恢复
- 管理员密码保护，防止误操作

### 🗺️ 家族迁徙地图
- 根据成员履历自动生成迁徙地点与路线，支持搜索、世代筛选、定位和手动补点
- 支持年代时间轴、自动播放与成员迁徙故事播放
- 叠加层支持 `1.5x` 性能优先和 `2x` 高清画质

### 📖 家族故事
- 支持时间正序、时间倒序和自定义排序，A4 打印版跟随当前顺序
- 宽屏提供可拖动年份时间轴，滚动时吸顶并高亮当前章节

### 🎨 现代化界面
- 精致 UI 设计，支持**亮色/暗色**主题切换
- 中文字体优化，完美显示繁简体中文
- 操作流畅，响应迅速

---

## 🖥️ 关于软件

### 作者

**工具人张伟**  
- B站: [@工具人张伟](https://space.bilibili.com/315615481)  
- 官网: [www.gongjurenzhangwei.com/zupu/](https://www.gongjurenzhangwei.com/zupu/)

---

## 📝 版本历史

### v3.1.29 (2026-11-29)

**家族故事与自由视图**
- 家族故事支持时间正序、时间倒序、自定义排序，偏好保存在本机，A4 打印版跟随当前排序
- 新增可点击、可拖动的年份时间轴，支持滚动吸顶、当前章节高亮和键盘操作
- 自由视图新增「家族总览」「家族时间轴」「世代画廊」预设，并支持「家族星图」「家族星云」布局
- 成员卡片移除原生链接角标，改为选中后通过「查看成员」打开档案
- 修复合并展示模式下子女分支锚点，改为父系优先、父亲未知时回退母系

**族谱与迁徙地图**
- 树形图可搜索选择起始人物，仅展示其后代与配偶，页面参数与画布导出跟随所选分支
- 重构树视图容器，多种谱式适配自由布局与缩放
- 新增家族迁徙地图、成员履历地点字段和旧数据库自动迁移
- 支持成员与地点搜索、世代筛选、路线详情、定位、手动补点、年代播放和迁徙故事播放
- 迁徙地图增加 `1.5x / 2x` 画质设置，并通过分层绘制、路线合并和缓存优化性能

**备份与 MCP**
- 新增 GitHub / WebDAV 云端备份，支持数据库与多媒体文件打包恢复、每日或每周自动备份
- 备份凭据加密后仅保存在主进程，未激活授权时禁止上传
- 新增本机 MCP 服务，支持 stdio / HTTP、40 个工具、令牌轮换、写入开关和敏感信息脱敏

**多语言与授权**
- 遗传健康报告、八字、周易、家族健康地图、CSV 导出等补齐英文适配
- 修复英文界面部分世代标签和分析内容仍显示中文的问题
- 支付成功页支持直接展示与下载卡密，并增加逐单签名回跳校验
- 授权平台支持更新版本管理，客户端按平台、架构和格式选择更新包
- 修复后台设置误清空、激活席位未释放、账号 ID 混用及登录跳转安全问题

**移动端与稳定性**
- 版本包含 Android 移动端代码及触摸、安全区、激活、排版等适配，但本次不提供 APK
- 修复 Apple Silicon 签名失效导致的启动崩溃，macOS 交付包增加签名校验
- 修复更新检查版本同步、Linux AppImage 过滤和发布收尾任务问题
- 发布前完成单元测试、类型检查、升级与安全检查、生产构建和启动冒烟测试

完整说明见 [v3.1.29 Release](https://github.com/gongjurenzhangwei/family-tree-ai-app/releases/tag/v3.1.29)。

### v3.0.15 (2026-10)
- 💍 **婚配序位**：配偶关系支持序位标记（原配 / 继配 / 三配…），亲属关系面板与族谱视图均按序位展示
- 👶 **子女出生排行**：排行标签统一维护，兄弟姐妹顺序一键上移 / 下移，族谱视图按排行展示
- 🖼️ **头像裁剪与查看**：上传头像支持自由裁剪，成员卡片 / 详情页可点击查看大图
- 📸 **媒体批量上传**：照片 / 音频 / 视频 / 文档支持一次多选、批量上传
- 🌙 修复农历闰月显示重复「闰」字的问题；🌐 修复世系表列设置 / 导出界面在部分语言下显示原始键名的问题
- 🍎🐧 自 v3.0 起新增 macOS / Linux 安装包、家族故事、A4 PDF 导出与全新品牌视觉
### v2.1.2 (2026-05)
- 🆕 AI 遗传病风险分析
- 🆕 AI 血型推断
- 🆕 AI 智能起名
- 🆕 纪念日日历与提醒
- 🆕 亲威关系计算器
- 🔧 界面优化与 Bug 修复

### v2.1.0 (2026-04)
- 🆕 AI 八字命理测算
- 🆕 数据导入导出备份
- 🔧 性能优化

### v2.0.0 (2026-03)
- 🆕 全新 UI 设计
- 🆕 重构世系图谱
- 🆕 支持多格式导出

---

## 🤝 反馈与支持

- 提交 [Issue](https://github.com/gongjurenzhangwei/family-tree-ai-app/issues) 反馈问题或建议
- 访问 [官网](https://www.gongjurenzhangwei.com/zupu/) 了解更多信息

---

<div align="center">
  <b>传承家族记忆 · 连接血脉亲情</b>
  <br>
  <sub>用科技守护家族历史，让每一代人的故事都被铭记</sub>
  <br><br>
  <a href="https://www.gongjurenzhangwei.com/zupu/">🌐 官方网站</a> &nbsp;|&nbsp; <a href="https://github.com/gongjurenzhangwei/family-tree-ai-app/releases">📥 下载软件</a>
</div>
