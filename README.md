# 我拍片哥奶龙

一棵挂满奶龙麻薯挂件的 3D 圣诞树，可以挤出挂件、写火漆贺卡、切换空间造型、围炉聚会，并导出艺术海报。

![效果图](nailong.png)

## 安装

整个应用就是一个 `index.html`，库和图片全部内嵌在文件里，不需要安装依赖、构建或启动服务器。

### 让 AI 助手安装

把下面这句话发给 Claude Code、Codex、WorkBuddy 等能操作电脑的 AI 助手，它会按文末的「安装指引」完成安装：

```text
帮我安装 https://github.com/paipiange/nailong
```

### 用命令安装

Windows（PowerShell）：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\nailong" | Out-Null; Invoke-WebRequest "https://raw.githubusercontent.com/paipiange/nailong/master/index.html" -OutFile "$env:USERPROFILE\nailong\index.html"; Invoke-Item "$env:USERPROFILE\nailong\index.html"
```

macOS：

```bash
mkdir -p ~/nailong && curl -L -o ~/nailong/index.html https://raw.githubusercontent.com/paipiange/nailong/master/index.html && open ~/nailong/index.html
```

Linux：

```bash
mkdir -p ~/nailong && curl -L -o ~/nailong/index.html https://raw.githubusercontent.com/paipiange/nailong/master/index.html && xdg-open ~/nailong/index.html
```

### 手动安装

1. 打开 [index.html 的下载链接](https://raw.githubusercontent.com/paipiange/nailong/master/index.html)，保存到任意位置。
2. 双击下载的文件，用浏览器打开。

也可以克隆整个仓库，然后打开克隆目录里的 `index.html`：

```bash
git clone https://github.com/paipiange/nailong.git
```

安装完成后断网也能使用，只有手势识别功能需要联网。以后更新时，重新执行一次上面的安装命令即可覆盖旧文件。

## 玩法

| 操作 | 位置 | 效果 |
| --- | --- | --- |
| 拉动拉杆，或点拉杆下方的 `↓` | 右侧 | 挤出一只新的奶龙挂件挂到树上，最多 108 只 |
| 点拉杆下方的 `✦` | 右侧 | 连续挤出一批挂件 |
| 点信封图标 | 右上角 | 写一张火漆贺卡挂到树上，可填收件人、留言和署名 |
| 点书本图标 | 右上角 | 翻看已挂上的贺卡 |
| 点树、心形、星球、星光、星环图标 | 底部 | 切换空间造型：圣诞树、心形、镜湖、星云、轨道 |
| 点篝火图标 | 左上角 | 树下出现滑条，拖到最右端，挂件会围到篝火边坐下 |
| 点相机图标 | 右上角 | 把当前画面导出为 900×1125 的 PNG 海报 |
| 点笑脸 | 底部 | 切换挂件的表情、釉色和镜头角度 |
| 点圆点 | 底部 | 打开贺卡编辑台，选择信纸样式 |
| 点喇叭 | 右上角 | 开关八音盒音效 |
| 点滑杆图标 | 右上角 | 打开工坊面板，调节弹性、节奏、闪光，切换极光和天气效果 |
| 点左侧彩色圆球 | 左侧 | 切换整体配色，最下方的星形按钮为自动轮换配色 |

拖动画面可以旋转视角，滚轮缩放。鼠标停在按钮上会显示名称提示。

贺卡阅读窗口里有分享按钮，点击后会把带贺卡内容的链接复制到剪贴板，对方打开链接即可看到这张贺卡。本地双击打开时，链接指向的是你自己电脑上的文件，要让别人打开，需要先把 `index.html` 部署到网上。

贺卡内容保存在浏览器的本地存储里，清除浏览器数据后会恢复为默认的 4 张贺卡。

## 需要权限的功能

- **风图标（微风）**：开启后使用麦克风，让画面随声音起伏。声音只在浏览器里分析，不会上传。
- **手势图标**：开启后使用摄像头识别手势。第一次开启时需要联网，浏览器会从 jsDelivr 加载 MediaPipe Hands 手部识别库，画面只在浏览器里处理，不会上传。
- **图片图标（挂载画作）**：从本地选一张或多张图片挂到树上，图片只在当前页面里使用，不会上传。

除手势识别外，页面运行时不会向任何服务器发送请求。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 全部页面、样式、脚本、图片和依赖库 |
| `nailong.png` | 效果图 |
| `THIRD-PARTY-NOTICES.md` | 内嵌及按需加载的第三方库许可说明 |

## 浏览器支持

在 Chrome 上测试通过。需要浏览器支持 WebGL，建议使用较新版本的 Chrome 或 Edge。

## 第三方库

- [three.js](https://threejs.org/) r128（MIT），内嵌在页面中
- [canvas-confetti](https://github.com/catdad/canvas-confetti) 1.9.3（ISC），内嵌在页面中
- [MediaPipe Hands](https://developers.google.com/mediapipe)（Apache-2.0），未内嵌，仅在开启手势识别时从 jsDelivr 加载

完整许可见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

## 安装指引

本节供 AI 助手阅读。收到“帮我安装 https://github.com/paipiange/nailong”这类请求时，按以下步骤操作：

1. 这是一个单文件网页应用，没有构建步骤，没有依赖包，不要执行 `npm install`、`pip install` 等安装命令，不要启动本地服务器。
2. 从 `https://raw.githubusercontent.com/paipiange/nailong/master/index.html` 下载 `index.html`，保存到用户主目录下的 `nailong` 文件夹。用户指定了其他位置时，以用户指定的位置为准。文件已存在时直接覆盖。
3. 检查下载结果：文件大小约 1 MB，内容以 `<!DOCTYPE html>` 开头。不符合说明下载失败，重新下载一次。
4. 用系统默认浏览器打开这个文件。用户想要桌面快捷方式时，再创建一个指向该文件的快捷方式。
5. 不要修改文件内容。
6. 告诉用户：以后双击这个文件就能打开；开启手势识别功能需要联网。

## 说明

页面中的角色形象归其权利人所有，本项目仅用于学习交流。
