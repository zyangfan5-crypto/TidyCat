<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<h1 align="center"><img src="assets/tidycat.png" width="104" alt=""><br>TidyCat</h1>

<p align="center">
  <strong>让一只小猫，帮你收拾桌面。</strong><br>
  选好文件，点一下小猫。它会坐着扫地机出发，把这一批文件收进桌面上的新文件夹。
</p>

<p align="center">
  <a href="https://github.com/zyangfan5-crypto/TidyCat/releases/download/v0.1.9-beta/TidyCat-Preview.dmg"><img src="assets/download-zh.png" width="216" alt="下载 TidyCat v0.1.9 Beta 安装包"></a><br>
  macOS 14 及以上 · Apple 芯片与 Intel · <a href="https://github.com/zyangfan5-crypto/TidyCat/releases/tag/v0.1.9-beta">v0.1.9 Beta</a>
</p>

<p align="center">内测版尚未通过 Apple 公证，macOS 可能会阻止打开。请保留系统安全设置。</p>

<p align="center">
  <img src="assets/TidyCat.gif" width="960" alt="点击桌面底部的小猫后，它乘着扫地机从屏幕上方出发，依次收起音乐、文档和照片。每收起一项，左下角的文件夹就会亮一下。"><br>
  <em>模拟桌面上的加速演示，使用 TidyCat 的原版动画。</em>
</p>

## 0.1.9 新功能

- **登录时自动启动**。从「应用程序」启动 TidyCat，在菜单栏爪印中勾选此项。登录后小猫会出现，文件仍由你手动选择和整理。
- **校准刘海位置**。如果圆角托盘与刘海没有对齐，可以在爪印菜单里预览并微调宽度和水平位置。
- **使用说明与权限**。可查看当前应用的路径和辅助功能状态。内测版使用临时签名，换包后可能需要重新授权。

## 先和小猫打个招呼

1. 打开下载的 `TidyCat-Preview.dmg`，把 TidyCat 拖进「应用程序」。弹出磁盘，再从「应用程序」启动。
2. 首次打开时点 **「先试动画」**。无需授权，也不会移动文件。以后可以从菜单栏的爪印再次体验。
3. 想看看小猫的表情？把鼠标移到主屏幕底部的小胶囊上，停留两秒。它可能会眨眼、微笑，或露出爱心眼。

## 第一次整理

先用两份临时文件试试。实际整理需要在「系统设置 → 隐私与安全性 → 辅助功能」中允许 TidyCat 读取 Finder 的选中项和图标位置，并按系统提示允许访问桌面。

1. 在主屏幕桌面上选中两份文件。如果开启了「叠放」，先展开它。
2. 移到屏幕底部的小胶囊，看到「整理 2 项」后点一下小猫。首次整理时，点 **「移入文件夹」** 确认。之后点击小猫就会直接开始移动。
3. 从菜单栏爪印选择 **「打开最近的整理文件夹」** 查看结果，或点 **「撤销上次整理」** 把文件移回桌面。

每批都有独立的文件夹，依次叫做 `TidyCat 整理`、`TidyCat 整理 2`……文件少时，小猫会逐个伸爪。一次选中 6 项或更多时，它会减少伸爪次数，让扫地机直接驶过部分图标。

## 文件去了哪里？

- **移动的是原件。** 普通文件夹会整个移入。请保留整理文件夹，即使卸载 TidyCat 也一样。开启 iCloud 桌面时，移动可能同步到其他设备。
- **随时可以停。** 点菜单栏的停止图标即可。已移入的文件会留在新文件夹内。
- **只能撤销最近一次实际移动过文件的整理。** 撤销后空文件夹会保留。遇到重名或文件身份变化时，小猫会跳过该项，不会覆盖现有文件。
- **只处理能核实的选中项。** 隐藏项目、磁盘、应用包、替身、符号链接及之前的整理文件夹都会跳过。

TidyCat 在本机处理文件，无需账号。最近一批的撤销记录包含文件名和文件标识，保存在 `~/Library/Application Support/TidyCat/last.json`。

## 反馈与来源

遇到问题时，欢迎[提交反馈](https://github.com/zyangfan5-crypto/TidyCat/issues/new)。请附上 macOS 版本、芯片类型和复现步骤。截图前请遮住私人文件名。

TidyCat 改编自 [Tidybo v0.1](https://github.com/astapable/tidybo) 的 Finder 辅助功能读取代码与动作设计。上游采用 [PolyForm Noncommercial 1.0.0](LICENSE.md) 许可。

Required Notice: Copyright (c) 2026 astapable (https://github.com/astapable/tidybo)
