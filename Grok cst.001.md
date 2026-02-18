# Grok-conversation-summary.001
Win10/11 and office activation,comparison between different activation's way,how Tsforge work, the best western software for system coloning and garbage deleting
# Windows 激活 & 系统相关知识总结（2026 年 2 月）

## 1. 激活方式总览

### 官方合法方式
- Retail 金钥：永久、可转移（有限次数）
- OEM 金钥：绑定硬件，不可转移
- Digital License (HWID)：硬件指纹 + 微软账号云端绑定，永久
- Volume Licensing：MAK（永久，次數有限） / KMS（企业内网，180 天自动续）

### 非官方（灰色）主流方式（风险递增）
- Online KMS：180 天续期，公共服务器（如 kms.03k.org）
  - 风险：服务器被封、记录 IP、推送恶意更新
- KMS38：伪造到 2038 年，已被 2025 年 11 月补丁大量封杀，几乎失效
- HWID 模拟：伪造 GenuineTicket.xml，永久数字授权，目前最稳
- TSforge（MAS 新方法，2025 年开发）：直接修改 SPP 数据库（tokens.dat 等）
  - 永久激活 Win7–11 + Office 2013–2024 + ESU
  - 子模式：ZeroCID / KMS4k（完全离线） / StaticCID（Win11 24H2+ 需联网）
- Ohook：专用于 Office 永久激活

### 风险对比
- 最高风险：破解 Loader（Daz 等） → 极高木马/勒索风险
- 中高：不明 KMS .exe / ZIP 工具 → 真实案例多（CryptBot、clipper、RAT）
- 中低：纯 slmgr + 知名公共服务器 → 主要是隐私 + 失效风险
- 最低：MAS 官方 GitHub 脚本 → 开源、可审查、无后门

## 2. 关键工具 & 项目
- **MAS**（Microsoft Activation Scripts）
  - GitHub: massgravel/Microsoft-Activation-Scripts
  - 一键运行：`irm https://get.activated.win | iex`
  - 支持 HWID / Ohook / TSforge / Online KMS
  - 作者：不营利、不收捐款、代码透明
- **TSforge**：MAS 内置最强方法，直接攻击 SPP 核心
  - 离线推荐：手动选 ZeroCID 或 KMS4k
  - Office 激活：无需登录微软账号，一起永久

## 3. Office 语言切换（已装英文版）
- 文件 → 选项 → 语言 → 添加中文（繁体/简体）语言配件包
- 设为首选 → 重启所有 Office 应用
- 无需重装程序

## 4. 系统升级 / 降级 & 备份
### 升级（Win10→11 或 Win11 内升级）
- 官方支持「保留个人档案和应用程式」原地升级
- 克隆仅作保险（万一失败可换回旧盘）

### 降级（Win11→10）
- 官方只支持干净安装，无法保留软件/注册表
- 建议：提前克隆旧系统盘当后路

### 备份 & 克隆工具（推荐免费强大版）
- **Hasleo Backup Suite Free**（完全免费，支持克隆）
  - System Clone：只克隆系统分区（EFI + C + Recovery），速度快
  - Disk Clone：完整克隆整个盘
  - 步骤要点：
    1. 新盘接上（空间 ≥ 旧盘已用）
    2. 选 System Clone → 源：旧系统盘 → 目标：新盘
    3. 勾选 SSD 优化 → 执行
    4. 克隆完 → BIOS 设新盘为第一开机 → 直接使用（无需导入）
- 克隆意义：新盘即完整可开机系统副本，保留激活/软件/设定

## 5. Windows 10 ESU（延长安全更新）
- 官方：1–3 年（消费者 1 年，商业可买 3 年）
- 非官方：4–6 年靠手动安装 LTSC 更新包（UUP Dump 下载 .msu，手动 dism 安装，不保证稳定）

## 6. 美国常用工具（对比中国）
- 驱动更新：IObit Driver Booster（最流行），Snappy Driver Installer（最干净）
- 安全软件：Microsoft Defender 为主，第三方 Norton 360 / Bitdefender 最受欢迎
- 垃圾清理：Windows 自带（Storage Sense + Disk Cleanup + Microsoft PC Manager），第三方 CCleaner 常见但争议大，BleachBit / PrivaZer 更好评

## 7. PowerShell vs CMD
- CMD：传统、纯文字、批处理简单
- PowerShell：现代、物件导向、强大脚本、跨平台（7+）
- 推荐：现在用 PowerShell（别名兼容 CMD 命令）

保存建议：
- 直接复制以上内容到 .md 文件
- 用 Obsidian / Typora / VS Code 打开（渲染更美观）
- 长期存档：放 GitHub / Gitee 仓库，或 Obsidian Vault