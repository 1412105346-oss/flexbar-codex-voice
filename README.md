# GPT 语音助手 · 当前对话与动态云球

[下载单个插件](https://github.com/1412105346-oss/flexbar-codex-voice/releases/latest/download/local.codex.voice.flexplugin) · [下载完整七键面板](https://github.com/1412105346-oss/flexbar-codex-power/raw/main/GPT-Panel-Mac.zip) · [FlexGate 页面](https://flexgate.enilinx.com/home/page/detail/4c00b79eacf64d02b69d0361f56cf3d5)

![组件预览](preview.png)

轻点蓝色声波，在当前对话里开始语音聊天。接通后会出现流动的蓝白云球。再点云球结束，连接中再点可取消。只想把说话转成文字，请用面板上的灰色麦克风。

在 Mac 安装 FlexDesigner 和带有语音聊天入口的 ChatGPT 桌面版，登录后先试一次桌面语音。在「系统设置 → 隐私与安全性」中允许 ChatGPT 使用麦克风、FlexDesigner 使用辅助功能。安装插件，搜索「GPT 语音聊天」拖到页面，建议宽度 120，保存并上传到 Flexbar。

优先使用当前可见的聊天。没有聊天页时才尝试新建。输入框有草稿或正在回答时，先等蓝色声波按钮出现。若小屏与桌面状态不同，请在桌面确认通话是否已结束。

需要 macOS 14.2 或更高版本、FlexDesigner 2.0.1 或更高版本和兼容的 Codex 桌面界面。插件通过本机辅助功能操作语音按钮，通过桌面事件与音频活动判断通话状态。云球是状态动画，插件本身不录音。

## 搭配 GPT 控制面板

![七键面板](device.png)

首次使用建议下载完整包。解压后先安装四个 .flexplugin，再通过 FlexDesigner 的「文件 → 导入页面」导入 GPT-Panel.flexpage。按住说话和发送键已随页面配置。已有同名按键时，先备份，更新对应插件即可。
