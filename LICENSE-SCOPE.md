# 授权范围说明 / License Scope — camera-watermark-pwa

生效日期：2026-12-18。本文件是 `camera-watermark-pwa` 仓库授权范围的精确说明；标准许可证文本以根目录文件为准。

## 1. 总体结构

- 自研应用核心：**PolyForm Noncommercial License 1.0.0**，见 `LICENSE`。
- 自有内置模板数据与迁移前历史版本：**MIT License**，见 `LICENSE-MIT` 与 `templates/LICENSE`。
- 用户用本软件处理、生成的照片与作品：另见 `COMMERCIAL-WORK-PERMISSION.md`，允许商业摄影、客户交付、自媒体、电商等正常作品产出。
- 第三方代码、品牌素材、商标与服务：保留各自许可，本说明不转移商标权。

## 2. 精确范围

### 2.1 PolyForm Noncommercial 1.0.0：自研核心

以下文件/目录属于自研应用核心（`templates/` 明确列出的 MIT 数据除外）：

- `index.html` 中的界面、EXIF、渲染、导出、PWA 交互、Service Worker 注册与更新逻辑；
- `sw.js`、`manifest.json`、`splash-preview.html`；
- `README.md`、`PWA部署与iOS使用说明.md` 等项目文档（其中引用的第三方内容除外）。

`index.html` 内联的 JSZip、pako 等第三方代码保留其文件内原始许可与版权块，不适用 PolyForm。

### 2.2 MIT：模板数据与历史版本

- `templates/frames.js`、`templates/text-presets.js`、`templates/README.md`、`templates/LICENSE`：已抽取的自有内置模板**数据**（画框分类/画框参数、一键文字模板预设）。模板渲染与交互逻辑仍在 `index.html`，属于 PolyForm 核心。
- 迁移生效提交之前的全部提交、Tag 与 Release：继续按当时的 MIT License 授权；不重写 Git 历史、不删除旧 Release/Tag、不撤销已授予的 MIT 权利。`LICENSE-MIT` 为该 MIT 文本与白名单部分的文本。

### 2.3 第三方素材、商标与数据

- `presets/` 下品牌 Logo/GIF、`icons/`、`cwm-logo.png`、`cwm.ico` 等：相机/手机品牌标识、本项目标识或第三方素材；商标权与版权归各自权利人，PolyForm/MIT 均不构成商标授权。
- 本仓库不分发机型数据库；若未来引入 `android_models.json` 等数据，将在引入时单独标注来源与许可（例如 CC BY-NC-SA 4.0），且该类非商业/相同方式共享数据不受《商用作品额外许可》覆盖。
- 第三方依赖与服务（GitHub Pages、浏览器 API 等）遵循各自条款。

## 3. 商用作品与软件商用的边界

允许用户使用本 PWA 处理、生成照片与作品并用于商业摄影、客户交付、自媒体、电商等活动；该许可不允许第三方未经书面授权将软件核心用于销售、托管/SaaS、批量代处理、商业再分发或嵌入式集成。超出 PolyForm NC 的软件商业使用需取得版权所有者书面授权。第三方素材、数据、字体与商标不在额外许可范围内。

## 4. 生效边界

- 新生效边界为许可证迁移提交 `d87779e`（annotated tag `license-polyform-20261218`）；其前一提交 `cead31c` 为 build20 功能版本，SW 缓存为 `cwm-pwa-v3.0.26`。
- 不宣称迁移前版本的商业使用受到新许可证限制。

## 5. 分发说明

PWA 无 NSIS 安装许可页；许可以仓库根文件、`templates/LICENSE` 与“关于”弹窗许可行为准。Service Worker 对同源静态资源采用运行时缓存，`templates/` 作为同源脚本随站点部署并被缓存；发布时按 `sw.js` 注释决定是否提升 `CACHE` 版本。
