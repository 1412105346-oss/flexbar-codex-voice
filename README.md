# GPT 语音助手 · 当前对话与动态云球

[下载单个插件](https://github.com/1412105346-oss/flexbar-codex-voice/releases/latest/download/local.codex.voice.flexplugin) · [下载完整七键面板](https://github.com/1412105346-oss/flexbar-codex-power/raw/main/GPT-Panel-Mac.zip) · [FlexGate 页面](https://flexgate.enilinx.com/home/page/detail/4c00b79eacf64d02b69d0361f56cf3d5)

## 1.2.0 使用说明

轻点蓝色声波，在当前对话开始语音聊天。连接时声波跳动，接通后变成流动的蓝白云球，再点结束。连接中再点可取消。没有可见聊天页时才尝试新建。

1.2.0 增加七键面板的跨窗口听写和发送。打开 ChatGPT 桌面版并保留目标对话，切到其他应用后按住灰色麦克风，ChatGPT 会回到前台。松开结束听写，核对文字后轻点蓝色上箭头发送。插件识别不到输入框时会拦下已接管的发送操作。

在 FlexDesigner 中更新同名插件，保留原来的语音助手、听写、发送三个按键。跨窗口功能依赖同页的语音助手、兼容的 USB Flexbar 和默认键位。灰色麦克风按下与松开各触发一次 ⌘⇧D，蓝色上箭头使用 Enter。请先在空白文本窗口测试。若驱动或权限不可用，原快捷键可能仍作用于前台应用。

需要 macOS 14.2 或以上、FlexDesigner 2.0.1 或以上及支持语音的 ChatGPT 桌面版。按系统提示允许 FlexDesigner 使用辅助功能、ChatGPT 使用麦克风。插件在本机识别设备按键、语音状态和窗口控件，不记录键入内容。通话由 ChatGPT 处理。

![组件预览](preview.png)

## 搭配 GPT 控制面板

![七键面板](device.png)

首次使用建议下载完整包。解压后先安装四个 .flexplugin，再通过 FlexDesigner 的「文件 → 导入页面」导入 GPT-Panel.flexpage。按住说话和发送键已随页面配置。已有同名按键时，先备份，更新对应插件即可。
