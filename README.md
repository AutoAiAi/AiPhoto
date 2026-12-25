<div align="center">

# AiPhoto（原 XPhoto）· 离线人像精修与设计工作台

## 说一句话，照片就修好了。

不用学 PS，不用调参数。照片拖进来，说出你要的样子，AI 在你的电脑上把活干完。

[下载 AiPhoto v1.3.6](https://github.com/autoaiai/AiPhoto/releases/latest) · [官网](https://autoaiai.com/aiphoto/) · [使用手册](https://autoaiai.com/aiphoto/help/help.html)

**全程离线** · **Windows 一键安装** · **29 种相机 RAW** · **8 种界面语言**

<img src="https://autoaiai.com/aiphoto/assets/p1.webp" width="440" alt="AiPhoto 精修示例人像">

</div>

---

## 三步，就完事

没有图层、没有通道、没有一堆滑杆。剩下的时间留给审美。

| | | |
| --- | --- | --- |
| **01 拖进来** | **02 说需求** | **03 导出** |
| JPG、PNG、HEIC 和 29 种相机 RAW 都能直接拖进窗口 | 一句话，或者点一下预设。AI 自己找人脸、皮肤和主体 | 按原图尺寸重算，300dpi 证件照也能直接排版打印 |

## 把繁琐的活交给 AI

常用的都在一个窗口里，不用在几个软件之间来回倒。

- **一键精修** —— 磨皮、匀肤、瘦脸，AI 只动皮肤，不动头发和衣服。
- **证件照** —— 一寸二寸、护照签证，自动按脸构图，300dpi 排版打印。
- **AI 抠图** —— 发丝级边缘，一键换背景。
- **智能消除** —— 圈一下，路人、杂物、水印都消失。
- **液化美体** —— 推哪里改哪里，只作用在人体上。
- **AI 海报** —— 说一句话出底图，文字和形状图层都能再改；拼图（网格 / 婚纱照排版）里也能就地加花字、画装饰线。

想要更精细的控制？选区、钢笔、自由变换（PS 那套读数）、调整图层、智能对象、图层组、参考线、切片也都在，专业活照样接得住。

## 照片不出这台电脑

给客户修片，最怕原图躺到别人的服务器上。AiPhoto 从架构上就不给这个可能。

- **本地推理**：人脸、蒙版、抠像、消除全在本机跑，没有上传照片的入口。
- **设置留在本机**：预设与日志写在用户目录，软件里没有云端模型通道。
- **只有两处联网**：检查更新、下载 AI 模型。照片没有第三条出去的路。

## 装好就能用

当前正式版 **v1.3.6**，Windows x64 完整安装包，双击安装，不用配环境；装过旧版会在后台静默更新，下次启动时自动装好，不打断正在修的图。安装包自带 VC++ 运行库。

[下载 AiPhoto Windows x64 · v1.3.6 · 约 131 MB ↗](https://github.com/autoaiai/AiPhoto/releases/download/v1.3.6/AiPhoto-1.3.6-win-x64.exe)

- 系统要求：Windows 10 / 11 x64；显卡可选（支持 DirectML 会加速 AI，没有也能全程 CPU）；安装后约 390 MB，AI 模型按需下载。
- 完整使用手册（18 章，可离线打开、可打印）：[在线版](https://autoaiai.com/aiphoto/help/help.html)，安装包内也自带一份。
- 本版变化：**拼图界面点顶栏「文字 / 钢笔 / 形状 / 路径」不再跳回精修**，工具在拼图画布上就地可用；更早版本见 [全部更新说明](https://github.com/autoaiai/AiPhoto/releases)。

## 配套设计 Skill

`skills/aiphoto-design/` 是配套的设计能力说明包，装在支持 Skill 的 AI 客户端里，就能用自然语言生成海报/主图，并**直接在 AiPhoto 里打开成可编辑图层**（文字、形状都能就地改）。

```
skills/aiphoto-design/
├── SKILL.md                        # 设计规范：画布、配色、字号、安全区、spec 协议
└── scripts/
    ├── validate-design-spec.mjs    # 校验/钳制 design spec（越界、非法 type、锚点告警）
    └── open-in-aiphoto.mjs         # 把底图 + spec 投递给运行中的 AiPhoto，自动打开
```

推荐写法：只写 `kit`（品类）+ `layout`（版式）+ 每条文字的 `role`，坐标、字号、对齐、字距、配色、装饰由 AiPhoto 按品类套件自动排（见 `SKILL.md` §二·七）；手写坐标的老写法仍完全兼容。投递目录：安装版 `%APPDATA%\portrait-lab\incoming`，开发版 `<项目>\.dev-data\incoming`。图片旁放同名 `.json`（`{texts:[...],shapes:[...]}`），底图须干净无字。

## 环境说明

- 从终端启动若「一闪就退、日志里没有 boot」，检查是否设了 `ELECTRON_RUN_AS_NODE=1`，清掉再启动。
- 安装版数据目录：`%APPDATA%\portrait-lab`（日志在 `logs\main.log`）。
