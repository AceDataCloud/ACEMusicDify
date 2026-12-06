<!-- Generated from readme/README_zh_Hans.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# ACE Music Dify 插件

[English](README.md) · [源码](https://github.com/AceDataCloud/ACEMusicDify) · [隐私说明](https://github.com/AceDataCloud/ACEMusicDify/blob/main/PRIVACY.md)

在 Dify 中生成歌曲和歌词、导入参考素材，以及查询原任务和获取音轨。Dify 市场用户可安装 [Ace Media and Tools](https://marketplace.dify.ai/plugin/acedatacloud/ace_media)，使用合集内的 **ACE Music** 工具。

## 安装与配置

1. 如果工作区允许本地包，可从 [GitHub Releases](https://github.com/AceDataCloud/ACEMusicDify/releases)下载 `.difypkg`，在 Dify 选择 **Plugins → Install → Local Package**。
2. 登录 [Ace Data Cloud 我的应用](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen)，在**通用应用**复制具有 ACE Music 权限的 API Key。没有密钥时选择 **Create API Key**；要使用独立受限的密钥，可选择 **Manage Keys → Create**。
3. 打开 **Integrations → Tools → ACE Music**，使用合集时打开 **Ace Media and Tools**，在凭据字段填入原始 Key。Dify 需要通过 HTTPS 访问 `api.acedata.cloud`。独立插件保存凭据时只查询任务历史。

## 使用

| 操作 | 输入与结果 |
|---|---|
| 生成歌曲 | 输入歌曲描述，或提供歌词、风格和标题。使用 v1.1 参考素材时同时传入素材 ID 和类型。 |
| 导入参考素材 | 提供有权使用的公开 MIDI、图片或视频 HTTPS URL，保存导入任务 ID，成功后读取素材 ID。导入参考 MP3 音轨使用单独的工具。 |
| 处理已有音轨 | 可使用本人有权使用的音轨进行翻唱或混合，也可生成歌词。 |
| 查询任务与历史 | 保留创建时返回的 `task_id`，按原 ID 查询单个或多个任务，或通过分页查看历史。 |

生成歌曲、导入素材和写歌词分别计费。任务未结束时查询原 `task_id`。若请求在返回 ID 前断开，先检查任务历史。部分成功时可从 `response.data[].audio_url` 获取已交付的音轨。[当前服务和价格](https://platform.acedata.cloud/services/024e09b4-52cf-5e98-a91a-efedf43104c4?utm_source=github&utm_medium=referral&utm_campaign=evergreen)
