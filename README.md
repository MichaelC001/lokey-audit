<div align="center">
  <br>
  <img src="./docs/assets/icon.png" alt="Lokey App Icon" width="120">
  <br>
  <h1>Lokey (Security Audit & Showcase)</h1>
  <p><strong>纯离线、零联网的 iOS 中文输入法 · 对齐原生键盘布局与手感</strong></p>
  <p>支持 26 键全拼与一笔滑行、纯英文离线补全纠错、九宫格 9 键及小鹤/自然码/微软/搜狗双拼，Mach-O 二进制符号表与沙盒权限清单独立可审计</p>
  <p>
    <a href="https://lokeyink.com/"><strong>🌐 产品官网与互动体验页</strong></a> ·
    <a href="https://apps.apple.com/app/lokey/id6837653938"><strong>🍎 App Store 下载</strong></a> ·
    <a href="#中文说明">简体中文</a> ·
    <a href="#english">English</a> ·
    <a href="#external-lexicon-packs">📦 外部词库包 (.lokeypack)</a> ·
    <a href="./AUDIT_REPORT.md">🛡️ 二进制审计报告</a> ·
    <a href="./PRIVACY.md">🔒 隐私政策</a>
  </p>
  <p>
    <a href="https://lokeyink.com/"><img alt="Product Showcase" src="https://img.shields.io/badge/%E4%BA%A7%E5%93%81%E5%AE%98%E7%BD%91-Lokey%20Showcase-1D232A?style=flat-square"></a>
    <a href="https://apps.apple.com/app/lokey/id6837653938"><img alt="App Store" src="https://img.shields.io/badge/App%20Store-Download-0F172A?style=flat-square"></a>
    <a href="./AUDIT_REPORT.md"><img alt="Zero Network" src="https://img.shields.io/badge/Zero%20Network-0%20Sockets%20%2F%200%20Trackers-1E7E45?style=flat-square"></a>
    <a href="https://github.com/Kianuni/lokey-frost-pack"><img alt="Frost Pack" src="https://img.shields.io/badge/Frost%20Pack-556K%20Entries%20(mmap)-0EA5E9?style=flat-square"></a>
  </p>
</div>

<div align="center">
  <br>
  <img src="./docs/assets/studio-keyboard.png" width="185" alt="Lokey 1.0.6 体验台、一笔滑行与 1:1 液态玻璃键盘"/>&nbsp;&nbsp;
  <img src="./docs/assets/heatmap-dark.png" width="185" alt="Lokey 纯黑深色外观与点按、滑行双热区云图"/>&nbsp;&nbsp;
  <img src="./docs/assets/schemes-dark.png" width="185" alt="Lokey 六大输入方案与无级震动调校"/>&nbsp;&nbsp;
  <img src="./docs/assets/lexicon-dark.png" width="185" alt="Lokey 只读挂载 55.6 万词白霜扩展词库包"/>
  <br>
  <sub>▲ 1:1 液态玻璃键盘与一笔滑行、曜石深色双热区云图、全方案无级震动调校及 55.6 万词白霜包按需直读</sub>
</div>

---

<a id="中文说明"></a>

## 中文说明

**Lokey** 是一款纯离线、不联网的 iOS 中文输入法，支持 **26 键全拼（含常用词组一笔滑行）**、**纯英文（ABC）离线补全与纠错**、**九宫格 9 键（原生常驻双行顶栏与多音节连续选拼音）**、**小鹤 / 自然码 / 微软 / 搜狗双拼**与**展开屏对称分拆布局**，切过来不用重新找键位，安装包不含任何联网代码：

- **对齐 iOS 原生手感**：透明根视图透出 iOS 26 Liquid Glass 原生液态玻璃底座，精确对齐各尺寸 iPhone 高度及折叠展开屏内外双屏几何与光学中心；九宫格主页面常驻原生双行顶栏与横向选拼音条（支持整句多音节连续锁定与单击回退），候选栏支持四档字号（含特大档位）与上下文智能标点联想；点按跟手无边缘延迟，支持 26 键全拼下单指一笔连滑常用词组、上屏后退格快速替换同音字、长按 `123` 切纯英文并保留已敲字母、候选栏直接下拉展开筛字、长按展开键（`⌄`）一键收起键盘、横拖 `Shift` / 长按空格移动光标、长按表情键快切单手/分拆模式、空格左侧可配置快捷标点、成对括号引号自动闭合、智能数字时间半角标点（`12:00` / `3.14` / `localhost:8080`）与 `CoreHaptics` `0%–100%` 单脉冲无级震动。
- **「落墨 · Inkstone」端侧离线引擎**：内置端侧轻量神经滑行引擎、**纯英文（ABC）离线词补全与邻键/换位/缩写纠错**（点选自动补空格并在紧跟标点时收掉多余空格，空格自动纠错支持退格一键撤回，URL/邮箱/密码框自动防误改）、**26 键盲打与滑行手感自适应校准**（随日常使用贴合手指落点与易混音，不留原始轨迹）、**双向神经长句语义重排与邻键误触纠错**、**只读 `mmap` 离线语法增强（支持挂载万象中文上下文搭配）**、**下拉候选栏拼音/部首/笔画多维筛字**、**全小写句中中英混输**、**OpenCC 词级简繁实时切换**（简体 / 台灣正體 / 香港標準，繁体默认弯角引号 `「」` 且自学习联想同步转繁）、**实用符号与大量口语表情联想**、**本机 SQLite 自造词记忆（2–6 字词手选 1 次即升首位、整句语境记忆、点回候选 2 一键恢复、10 秒内退格自动撤销与 21 天遗忘曲线）与自定义快捷短语**（支持 `rq`/`sj`/`xq` 动态日期时间、系统文本替换与鼠须管 Rime `custom_phrase.txt` 本地安全书签双向同步），并支持只读零拷贝 `mmap` 热挂载可选 `55.6 万词` [白霜 `.lokeypack` 扩展包](https://github.com/Kianuni/lokey-frost-pack)（含在线免命令行[词库合包工坊](https://studio.lokeyink.com/)）与个人 Rime 词表，久用稳定不闪退。
- **不联网且 Mach-O 二进制与权限清单独立可审计**：宿主应用与键盘扩展在二进制层面均不含任何网络框架、Socket 符号或数据上传，首次打开连系统无线数据联网弹窗都不会弹。关闭系统「允许完全访问」即可使用默认 26 键点按与滑行、纯英文离线补全、内置词库及盲打纠错；开启仅用于本机 App Group 同步九宫格/双拼/简繁/模糊音等设置、个人词库、外置包与触感震动，依然不具备联网能力。

`Lokey-Audit` 是 **Lokey** 的公开安全审计与产品展示仓库，提供正式版权限/隐私清单、自动化零联网审计脚本与 Mach-O 二进制核验报告，方便安全研究者与用户独立验证键盘的**物理级零联网隔离**与**Apple 隐私清单声明**。

### 公开审计目录结构

- **[`manifests/`](./manifests)**：与正式版一致的宿主应用（`LokeyApp/`）与键盘扩展（`KeyboardExtension/`）全套 `Info.plist`、`Entitlements` 沙盒权限声明与 `PrivacyInfo.xcprivacy` 隐私清单。
- **[`scripts/audit_zero_network.sh`](./scripts/audit_zero_network.sh)**：零依赖自动化审计脚本，支持一键校验仓库内的权限/隐私清单，或直接对提取后的 `.ipa` / `Lokey.app` / `LokeyKeyboard.appex` 执行 `otool -L`、`nm -u` 与 `codesign` 深度扫描。
- **[`AUDIT_REPORT.md`](./AUDIT_REPORT.md)**：`Lokey 1.0.6 (Build 218)` 分发包 Mach-O 动态库依赖、未定义符号表、内嵌权限签名与 SHA-256 实测报告。
- **[`docs/`](./docs)**：产品官网与交互式输入实验室（<https://lokeyink.com/>）。

### 快速审计与独立验证

#### 1. 校验沙盒权限声明与 Apple 隐私清单
```zsh
./scripts/audit_zero_network.sh --manifests-only
```
自动检查宿主与键盘扩展的 `Info.plist`、`Entitlements` 与 `PrivacyInfo.xcprivacy`，验证无 `NSAppTransportSecurity`、`UIBackgroundModes`、`aps-environment`、iCloud 或网络扩展权限（仅保留本机共享容器 `group.com.kianuni.lokey`），且 `NSPrivacyTracking = false`、`NSPrivacyCollectedDataTypes = []`。

#### 2. 对二进制包执行 Mach-O 零网络符号审计
安全研究者对任意已提取的 `.ipa`、`Lokey.app` 或 `LokeyKeyboard.appex` 运行同一脚本，即可自动核验全部可执行文件的动态库与导入符号表：
```zsh
./scripts/audit_zero_network.sh /path/to/Lokey.ipa
```

或直接使用 macOS 原生系统工具手动核验：
```zsh
APP_DIR="Payload/Lokey.app"
EXT_DIR="$APP_DIR/PlugIns/LokeyKeyboard.appex"

# 1. 检查动态库依赖（0 个网络框架，键盘扩展亦不链接 StoreKit）
otool -L "$APP_DIR/Lokey"
otool -L "$EXT_DIR/LokeyKeyboard"

# 2. 检查未定义导入符号（0 个 Socket / URLSession / NWConnection / CFNetwork 符号）
nm -u "$APP_DIR/Lokey" | grep -E 'socket|connect|getaddrinfo|URLSession|NWConnection|CFNetwork' || echo "0 network symbols"
nm -u "$EXT_DIR/LokeyKeyboard" | grep -E 'socket|connect|getaddrinfo|URLSession|NWConnection|CFNetwork' || echo "0 network symbols"

# 3. 检查内嵌签名权限（仅含本机 App Group 容器）
codesign -d --entitlements - --xml "$EXT_DIR"
```

---

<a id="external-lexicon-packs"></a>

## 外部词库包（`.lokeypack`）格式说明与获取指引 / External `.lokeypack` Lexicon Guide

Lokey 内置开放许可的基础词库（开箱即用，无需联网），同时也支持用户通过本地文件导入被动的只读静态 `.lokeypack` 扩展基础词库包。Lokey 本体永远不会联网下载任何词库；用户手动导入本地文件后，App 在本机完成格式边界与 SHA-256 校验，再以只读方式热挂载至键盘扩展。

### 1. 社区开源扩展词库参考（独立仓库）
- **`Kianuni/lokey-frost-pack`**（独立开源外部词库、网页端词库合包工坊与离线编译器仓库）：
  - 仓库主页：<https://github.com/Kianuni/lokey-frost-pack>
  - iOS 快捷指令一键更新（更新Lokey词库）：<https://www.icloud.com/shortcuts/c68654181363442c8388d4c869d6da57>
  - 网页端词库合包工坊（Pack Studio，浏览器本地 Web Worker 免命令行合并 `.scel` / `.bdict` / `.qcel` / `.dict.yaml`）：<https://studio.lokeyink.com/>
  - 最新预编译 Release 下载：<https://github.com/Kianuni/lokey-frost-pack/releases/latest>（或高速镜像 <https://packs.lokeyink.com/latest/rime-frost.lokeypack>；`v0.9.12` 约 `83.81 MB`，含 `556,456` 条中文词条、`219,187` 条简拼索引、`21,348` 条英文与混输词条、`419,041` 条上下文搭配与单文件内嵌万象离线语法增强段 `4,635,441` 条搭配边及可独立校验的 `.sha256` 文件）

### 2. iOS 设备导入与更新步骤
1. **方式一（推荐）：iOS 快捷指令一键更新**
   - 在 iPhone 上安装官方快捷指令 **[更新Lokey词库](https://www.icloud.com/shortcuts/c68654181363442c8388d4c869d6da57)**，运行后经由 `packs.lokeyink.com` 下载最新 `rime-frost.lokeypack`，在系统快捷指令内完成本机 SHA-256 完整性校验，校验通过后自动唤起 Lokey 进入导入确认页（联网请求全程留在系统快捷指令内，Lokey 本体不含联网代码）。
2. **方式二：手动下载至「文件」App 或隔空投送导入**
   - 用系统浏览器从上方 Releases 页面或 `packs.lokeyink.com` 下载 `*.lokeypack` 文件至 iPhone「文件」App（或从 Mac 隔空投送 AirDrop 到 iPhone）；
   - 打开 **Lokey → 词库数据 → 导入外部 `.lokeypack` 词库包**（或进入「管理基础词库与已安装包」）选中该文件，也可在系统「文件」App 中点按该文件选择**分享 → 用 Lokey 打开**。
3. **本机校验与切换**：在预览页核对词条数、来源与 SHA-256 摘要后确认安装，即可切换生效；在「基础词库管理」中支持多包共存，可随时切回内置词库或左滑删除外部包。

### 3. 如何自行离线编译 `.lokeypack` 词库包
Lokey 不限制官方签名包，任何用户均可在电脑端使用 [`Kianuni/lokey-frost-pack`](https://github.com/Kianuni/lokey-frost-pack) 提供的零第三方依赖 Python 3 编译器离线打包（复现发布包、追更上游热词，或通过 `--extra-dict` 合入个人/行业 `.dict.yaml` 专业词表）：
```zsh
git clone https://github.com/Kianuni/lokey-frost-pack.git
cd lokey-frost-pack
./scripts/fetch_rime_frost.sh

# 直接编译标准包，或通过 --extra-dict 合入自定义 Rime .dict.yaml / TSV 词表
python3 scripts/build_lokeypack.py --extra-dict my_domain.dict.yaml -o dist/my-custom.lokeypack
```

> **English Summary**: Lokey ships with an independent built-in lexicon and never downloads dictionaries over the network. To install or update an external `.lokeypack`, run the official iOS Shortcut **[Update Lokey Pack](https://www.icloud.com/shortcuts/c68654181363442c8388d4c869d6da57)** (which fetches the latest `rime-frost.lokeypack` from [`packs.lokeyink.com`](https://packs.lokeyink.com/latest/rime-frost.lokeypack), verifies its SHA-256 checksum on-device inside Apple Shortcuts, and opens Lokey to import), merge custom wordlists locally in the browser via **[Pack Studio](https://studio.lokeyink.com/)**, or manually download/compile a `.lokeypack` ([`Kianuni/lokey-frost-pack`](https://github.com/Kianuni/lokey-frost-pack/releases/latest) / `python3 scripts/build_lokeypack.py --extra-dict my_domain.dict.yaml`) to the iOS **Files** app and open it via **Lokey → Lexicon Data → Import External `.lokeypack`** or **Share → Open in Lokey**. Lokey validates format bounds and SHA-256 locally before read-only `mmap` mounting and supports switching back to the built-in lexicon at any time.

---

<a id="english"></a>

## English

> 🌐 **Product Showcase & Interactive Demo**: **<https://lokeyink.com/>** · 🍎 **App Store**: **[Download on the App Store](https://apps.apple.com/app/lokey/id6837653938)** · Binary Audit Report: **[`AUDIT_REPORT.md`](./AUDIT_REPORT.md)** · Companion Lexicon Pack: **[`Kianuni/lokey-frost-pack`](https://github.com/Kianuni/lokey-frost-pack)** · One-Tap Update Shortcut: **[iOS Shortcut](https://www.icloud.com/shortcuts/c68654181363442c8388d4c869d6da57)** · Privacy Policy: **[`PRIVACY.md`](./PRIVACY.md)**

**Lokey** is an offline, zero-network iOS Chinese keyboard supporting **26-key Full Pinyin (with single-stroke word & phrase swipe)**, **pure English (`ABC`) offline completion & typo correction**, **9-key T9 Pinyin (with native permanent two-row top bar and chained multi-syllable locking)**, **Xiaohe/Ziranma/Microsoft/Sogou Shuangpin**, and **foldable split layouts**, built around **1:1 native iOS ergonomics** and **verifiable zero-data-collection privacy**. Powered on-device by the **Inkstone** engine, it combines an on-device neural swipe decoder, offline English autocorrect (smart auto-space, punctuation space collapse, 1-Backspace undo, and long-press `123` to switch to English while keeping already-typed letters), post-commit Backspace homophone replacement, adaptive blind-typing & swipe feel calibration, bidirectional sentence semantics, pull-down Pinyin/Radical/Stroke candidate filtering, contextual smart punctuation suggestions, Huge candidate font size, long-press chevron keyboard dismiss, inline lowercase CN-EN mixed decoding, word-level OpenCC Simplified/Traditional conversion (with default `「」` quotes for TW/HK and Traditional next-word suggestions), expanded utility symbols & spoken emoji triggers, left/right one-handed & split layouts, local user-phrase memory with undo rollback & bidirectional Rime `custom_phrase.txt` bookmark sync, single-pulse continuous `CoreHaptics`, and zero-copy `.lokeypack` `mmap` mounting, with zero networking frameworks or socket symbols in compiled binaries.

`Lokey-Audit` is the public security audit and showcase repository for **Lokey**, publishing exact sandbox entitlements, Apple Privacy Manifests, automated Mach-O verification tooling, and binary symbol audit reports so security researchers and users can independently verify physical zero-network isolation.

### Repository Contents

- **[`manifests/`](./manifests)**: Host App (`LokeyApp/`) and Keyboard Extension (`KeyboardExtension/`) `Info.plist`, `Entitlements`, and `PrivacyInfo.xcprivacy` manifests.
- **[`scripts/audit_zero_network.sh`](./scripts/audit_zero_network.sh)**: Automated zero-network auditor validating repository manifests (`--manifests-only`) and extracted `.ipa` / `.app` / `.appex` Mach-O executables (`otool -L`, `nm -u`, `codesign`).
- **[`AUDIT_REPORT.md`](./AUDIT_REPORT.md)**: Reproducible Mach-O dynamic library, symbol table, entitlement, and SHA-256 audit report for `Lokey 1.0.6 (Build 218)`.
- **[`docs/`](./docs)**: Official product showcase and interactive typing demo (<https://lokeyink.com/>).

### Audit & Verification Commands

1. **Manifest & Entitlement Isolation Check**:
   ```zsh
   ./scripts/audit_zero_network.sh --manifests-only
   ```
2. **Mach-O Binary & Symbol Verification (`.ipa` / `.app` / `.appex`)**:
   ```zsh
   ./scripts/audit_zero_network.sh /path/to/Lokey.ipa
   ```
   Or inspect directly with `otool -L`, `nm -u`, and `codesign -d --entitlements - --xml` as documented in [`AUDIT_REPORT.md`](./AUDIT_REPORT.md).

---

<p align="center">
  <sub>
    <strong>Kianuni 苹果生态矩阵 · Apple Ecosystem Works</strong><br>
    <a href="https://lovoxapp.com/"><strong>Lovox · 纯端侧离线语音</strong></a> ·
    <a href="https://github.com/Kianuni/Cutlo">Cutlo</a> ·
    <a href="https://github.com/Kianuni/Erosion-CN">Erosion-CN</a> ·
    <a href="https://github.com/Kianuni/AppleFlow">AppleFlow</a> ·
    <a href="https://github.com/Kianuni/AppleLens">AppleLens</a> ·
    <a href="https://github.com/Kianuni/WQGuard">WQGuard</a> ·
    <a href="https://github.com/Kianuni/Camlo">Camlo · 开幕</a> ·
    <a href="https://github.com/Kianuni/Enkard">Enkard</a>
  </sub>
</p>
