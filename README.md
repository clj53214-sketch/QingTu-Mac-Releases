# 青图 CAD 查看器 · Mac 版

在 Mac 上打开二维 DWG / DXF，隐藏家具图层，量出两面墙之间的距离，再把要讨论的局部连同测量标记导出为 PDF。图纸在本机处理。青图用于看图和测量，不支持改图。

**仅限 Apple 芯片 Mac，macOS 15 或更高版本。** 请先在苹果菜单的「关于本机」核对芯片和系统。Intel Mac 不适用。

## 先试启动，再决定是否购买

1. [下载青图 0.1.2 安装包（ZIP，约 45 MB）](https://github.com/clj53214-sketch/QingTu-Mac-Releases/releases/download/v0.1.2/QingTu-macOS-arm64.app.zip) · [查看校验值与发行说明](https://github.com/clj53214-sketch/QingTu-Mac-Releases/releases/tag/v0.1.2)。用系统归档工具解压，把 QingTu.app 移入「应用程序」。
2. 确认能看到「首次激活」窗口。**本版未经 Apple Developer ID 签名和公证，可能被系统拦截。打不开请勿付款。** 如有损坏、篡改或恶意软件提示，请停止安装，保留系统安全保护。
3. 购买前只能检查能否启动。看图、测量和导出均需激活。[在砖块儿购买 Mac 单机激活码，19.90 元，一次付费](https://zhuankuai.com/o/bread/u1OJYVqpL)。从订单复制激活码，在青图中联网激活，此后可在同一台 Mac 离线使用。

每份授权限一台 Mac。请保留订单，换机或重装系统前在旧机「授权管理」中联网停用。仅删除应用不会释放授权。

## 用示例图量出 18 米

激活后打开「示例图」，切换到模型空间。隐藏家具图层，开启「对象捕捉」，用「距离」依次点选标注 18000 的尺寸线两端。以毫米为单位时，换算后应为 18 米。

要分享一间房的面积，选「闭合面积」，沿墙角依次取点，按回车闭合。用「导出 PDF」框选这间房，勾选「包含该空间的测量结果」。请在关闭图纸前导出，临时标记不会写回原图。

- 如果图纸单位不明，先用已知长度校准。布局中的尺寸可能是纸面尺寸，导出的 PDF 会适配页面。
- 部分字体、外部参照或行业专用对象可能显示不全。关键尺寸请对照原图核实。

[下载中文上手指南](https://github.com/clj53214-sketch/QingTu-Mac-Releases/releases/download/v0.1.2/QingTu-Quickstart.zip) · [第三方组件源码及许可资料](https://github.com/clj53214-sketch/QingTu-Mac-Releases/releases/download/v0.1.2/QingTu-ThirdParty-Sources.zip)

此仓库仅用于发行，GitHub 自动生成的 Source code 压缩包不含应用程序。反馈问题时请勿公开激活码或客户图纸。
