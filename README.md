# MeanFlow Drifting Model Slides

这个仓库用于存放一份 HTML 幻灯片页面：`slides.html`。

## 在线查看

如果仓库已经开启 GitHub Pages，可以直接访问：

```text
https://huhu3126137582-design.github.io/MeanFlow-Drifting-Model/slides.html
```

如果这个链接暂时打不开，通常是因为 GitHub Pages 还没有开启，或者刚开启后还在部署。仓库维护者可以在仓库页面进入：

```text
Settings -> Pages -> Build and deployment
```

然后选择：

```text
Source: Deploy from a branch
Branch: main
Folder: / root
```

保存后等待一两分钟，再刷新上面的 GitHub Pages 链接。

注意：在 GitHub 文件列表里直接点击 `slides.html`，看到的通常是 HTML 源代码，不是正常网页效果。正常浏览请使用上面的 `github.io` 地址。

## 下载到本地使用

### 方法一：下载 ZIP

1. 打开仓库首页。
2. 点击绿色的 **Code** 按钮。
3. 选择 **Download ZIP**。
4. 解压下载得到的压缩包。
5. 在解压后的文件夹中双击 `slides.html`，用浏览器打开。

### 方法二：使用 Git 克隆

```bash
git clone https://github.com/huhu3126137582-design/MeanFlow-Drifting-Model.git
cd MeanFlow-Drifting-Model
```

然后用浏览器打开 `slides.html`。

Windows PowerShell 可以运行：

```powershell
start .\slides.html
```

macOS 可以运行：

```bash
open slides.html
```

Linux 可以运行：

```bash
xdg-open slides.html
```

## 重要说明

请不要只单独下载 `slides.html`。这个页面引用了仓库中的图片资源文件夹，例如：

```text
slides_assets/
arXiv-2505.13447v1/
arXiv-2602.04770v2/
```

如果只下载 HTML 文件而没有保留这些文件夹，页面中的部分图片会无法显示。

另外，页面中的数学公式依赖在线 MathJax CDN。正常联网时公式会自动渲染；如果完全离线打开，公式显示可能不完整。

## 幻灯片操作

打开页面后可以使用键盘控制：

- 右方向键 / 空格 / PageDown：下一页
- 左方向键 / PageUp：上一页
- Home：回到第一页
- End：跳到最后一页

也可以使用浏览器的打印功能导出 PDF。