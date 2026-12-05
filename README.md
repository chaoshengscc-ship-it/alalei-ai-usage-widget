# AI 用量总管 · AI Usage Manager（iOS Scripting 小组件）

一个桌面控件，看全你常用的 AI 服务还剩多少额度——不用再装一屏小组件，也不用打开四个 App 逐个查。

![大号预览](assets/preview-large.jpg)

## 支持的四家

| 服务 | 显示内容 | 数据来源 | 凭证 |
|---|---|---|---|
| ChatGPT / Codex | 5 小时窗口 + 每周窗口剩余 %、重置时间、完全重置次数 | ChatGPT 客户端内部接口（非官方） | 登录 access token（几天~十来天重粘一次） |
| DeepSeek | 账户余额（充值 / 赠送分开显示） | 官方 API `/user/balance` | API Key（长效） |
| ElevenLabs | 字符额度剩余 %、已用 / 总额、重置时间 | 官方 API `/v1/user/subscription` | API Key（长效） |
| Antigravity / Gemini | 各额度组剩余 %（按接口实际返回的桶动态显示）、重置时间 | Google Cloud Code 内部接口 | Google refresh token（粘一次长期有效，组件自动换发 access token） |

- 四种尺寸（小 / 中 / 大 / 特大）各自独立版式；小号有四宫格与轮换单卡两种样式可切换
- 每家独立开关、独立缓存：一家接口失败只灰自己那张卡，其余照常；断网时显示缓存并标注时间
- DeepSeek 余额的进度条是相对「参考满格」（默认 ¥100，设置页可改）的示意长度，不是剩余率

## 预览（合成图，数据为示例）

| 小号 | 中号 |
|---|---|
| ![小号](assets/preview-small.jpg) | ![中号](assets/preview-medium.jpg) |

| 特大号 |
|---|
| ![特大号](assets/preview-xlarge.jpg) |

<!-- 实机截图：待补（后续版本替换为真实桌面截图） -->

## 安装

1. iPhone 上安装 **Scripting** App（App Store 搜索「Scripting」）
2. 下载本仓库的 `AIUsage-v1.2.2.scripting`，用 Scripting 打开导入
3. 打开脚本的设置页，按你用的服务逐家开启，并**由你本人**在对应分段粘贴凭证（每家都带自诊断，粘没粘对当场能看到）
4. 长按桌面 → 添加小组件 → 选择 Scripting → 选本脚本，挑你要的尺寸

也可以让你的 AI Agent 替你装：把本仓库的 [`AGENT_INSTALL.md`](AGENT_INSTALL.md) 交给它，它会按协议一步步引导你——但**凭证永远由你本人在设置页粘贴，Agent 不经手**。

## 凭证红线（重要）

- 所有 token / API Key **只存在你自己手机本地**，只发往各家官方域名（`chatgpt.com`、`api.deepseek.com`、`api.elevenlabs.io`、`googleapis.com`），不经过任何第三方服务器
- **绝不要把凭证粘给任何人、任何聊天、任何网站**——尤其是让你把登录 session 整页粘出去的「代充 / 服务」，那是直接收走你的账号凭证
- 源码全量公开在本仓库 `src/`，导入前可自行核对每个网络地址；包内文件与 `src/` 逐一对应

## 已知限制

- ChatGPT 与 Antigravity 用的是客户端内部接口，官方改版时可能失效；失效了我有空会跟进，没空就归档，不承诺时间
- Antigravity 的 refresh token 获取需要在一台电脑上先装 Antigravity CLI 登录一次，设置页里有一步步说明；手机需要能直连 Google
- 本组件与 OpenAI、DeepSeek、ElevenLabs、Google 均无关，不构成任何服务承诺

## 维护说明

个人自用工具的开源分享版，**按现状提供，不承诺回复 issue、不承诺更新节奏**。
能跑就用，跑不了欢迎 fork 自行修改——这正是开源它的意义。

## English (brief)

**AI Usage Manager** is an iOS widget built with the Scripting app that shows your remaining quota for ChatGPT/Codex, DeepSeek balance, ElevenLabs characters and Antigravity/Gemini quota in a single widget. Credentials are pasted by you in the settings page, stored on-device only, and sent only to each provider's official API domain. See `AGENT_INSTALL.md` if you want your AI agent to walk you through the setup — it never touches your credentials. MIT licensed, provided as-is.

## License

MIT © 阿拉蕾AI梦工厂 ALALEI
