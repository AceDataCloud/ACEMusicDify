<!-- Generated from readme/README_zh_Hans.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# ACE Music Dify 插件

用创意或自己的歌词生成歌曲，也可以用已有音轨或参考素材引导创作。

[English](README.md) · [服务和价格](https://platform.acedata.cloud/services/024e09b4-52cf-5e98-a91a-efedf43104c4?utm_source=github&utm_medium=referral&utm_campaign=evergreen)

> **第一次生成歌曲**：从 Marketplace 安装 Ace Media and Tools 后，先配置 Ace API Key，再导入[生成歌曲](https://raw.githubusercontent.com/AceDataCloud/MediaDify/v0.2.11/examples/ace-music-quickstart.dify.yml)和[查询原任务](https://raw.githubusercontent.com/AceDataCloud/MediaDify/v0.2.11/examples/ace-music-task-lookup.dify.yml)。生成只运行一次，再用返回的 `task_id` 查询。音频链接在 `task_result.response.data[].audio_url`。独立版请使用下文的本地包模板。

## 1. 安装 ACE Music

### 从 Dify Marketplace 安装

在 Dify Marketplace 打开 [Ace Media and Tools](https://marketplace.dify.ai/plugin/acedatacloud/ace_media)，选择 **Install（安装）** 和目标工作区，然后在该插件下使用 **ACE Music** 工具。

### 本地安装

若工作区允许安装本地包，从 [GitHub Releases](https://github.com/AceDataCloud/ACEMusicDify/releases/latest) 下载 `.difypkg`。在 Dify 选择 **Plugins → Install Plugins → Local Package**，上传下载的文件。 此包在 Dify 中会显示为独立的 **ACE Music** 工具插件。

在所安装的插件里配置凭据，并使用与该插件对应的工作流。

## 2. 获取 API Key

1. 登录 [Ace Data Cloud 我的应用](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen)。若没有通用应用卡片，点击 **初始化通用应用**。
2. 在 **通用应用** 中创建并复制 Key，确认该应用有 ACE Music 权限。若要给 Dify 单独建一个 Key，选择 **管理密钥 → 创建**。

![复制 Key 或打开管理密钥](https://raw.githubusercontent.com/AceDataCloud/SunoDify/8d3d03570e73324220f111f7fe343da0792a8071/_assets/tutorial/get-api-key-en.png)

3. 单独建 Key 时，填名称并按需设置有效期和用量限制。若开启 **允许的 API**，首次生成与查询需要 `/acemusic/audios` 和 `/acemusic/tasks`。使用 Ace Media and Tools 时还需允许 `/v1/models`；使用歌词或参考素材时分别允许 `/acemusic/lyrics`、`/acemusic/assets`。

![创建用于 Dify 的独立 Key](https://raw.githubusercontent.com/AceDataCloud/SunoDify/8d3d03570e73324220f111f7fe343da0792a8071/_assets/tutorial/create-api-key-en.png)

## 3. 在 Dify 保存凭据

打开 **Integrations → Tools**，选择实际安装的 **ACE Music** 或 **Ace 媒体与工具**，进入 **API Key Authorization Configuration（API Key 授权配置）**。填授权名称，将原始应用 Key 粘贴到 **Ace Data Cloud Token**，确认可使用的成员后保存。粘贴时去掉 `Bearer ` 前缀和引号，Key 存在 Dify 凭据设置中。

ACE Music 保存时查询任务历史，Ace 媒体与工具保存时读取模型目录。Dify 需要能通过 HTTPS 访问 `api.acedata.cloud`。

## 4. 生成第一首歌

在 **Studio** 创建工作流，连接 **Start → 按描述生成歌曲 → Output**。**Model（模型）**选择 `acemusic-v1.1`，在 **Music or lyrics idea** 填写提示词。

```text
A gentle acoustic folk song about coming home at sunrise, with an intimate vocal and warm guitars.
```

![Dify 歌曲生成节点设置](https://raw.githubusercontent.com/AceDataCloud/ACEMusicDify/main/_assets/tutorial/create-song.png)

首次生成将参考素材相关字段留空，生成节点的 **Retry on Failure（失败重试）** 保持关闭。将生成节点的 `task_id`（String）映射到 Output。运行一次并复制任务 ID，这一步提交一笔计费生成请求。

| 已安装插件 | 提交一次 | 查询原任务 |
|---|---|---|
| Ace Media and Tools | [生成第一首歌](https://raw.githubusercontent.com/AceDataCloud/MediaDify/v0.2.11/examples/ace-music-quickstart.dify.yml) | [查询歌曲任务](https://raw.githubusercontent.com/AceDataCloud/MediaDify/v0.2.11/examples/ace-music-task-lookup.dify.yml) |
| ACE Music 本地包 | [生成第一首歌](https://raw.githubusercontent.com/AceDataCloud/ACEMusicDify/v0.2.7/docs/quickstart.dify.yml) | [查询歌曲任务](https://raw.githubusercontent.com/AceDataCloud/ACEMusicDify/v0.2.7/docs/task-lookup.dify.yml) |

在 Studio 选择 **Create App → Import DSL File**，分别导入两个 YAML 文件。运行前在工具节点选择保存好的 Dify 凭据。

## 5. 查询并播放歌曲

另建一个工作流，连接 **Start → 查询任务 → Output**。在 Start 添加名为 `task_id` 的字符串输入。在查询节点的 **Task ID** 中用变量选择器选中这个输入。将查询节点的 `result` 映射为名为 `task_result` 的 Object 输出。

填入生成时返回的任务 ID。若 `task_result.state` 仍在处理，稍等后只重跑查询工作流。生成成功通常返回两首候选，播放链接在 `task_result.response.data[].audio_url`。部分成功（`partial_failed`）时，同一列表可能包含可播放的音轨。

在 Test Run 中打开 **Detail → Output** 查看完整输出对象。

![Dify 查询输出中的示例音频链接](https://raw.githubusercontent.com/AceDataCloud/ACEMusicDify/main/_assets/tutorial/task-output.png)

已完成任务的输出形态如下，任务 ID 和 URL 仅为示例。

```json
{
  "task_id": "example-song-task",
  "task_result": {
    "id": "example-song-task",
    "state": "succeeded",
    "response": {
      "success": true,
      "status": "succeeded",
      "data": [
        {"audio_url": "https://example.com/track-1.mp3"},
        {"audio_url": "https://example.com/track-2.mp3"}
      ]
    }
  }
}
```

## 其他创作方式

已有完整歌词时，选择 **按歌词生成歌曲** 并填入风格和标题。**导入参考 MP3** 得到的音轨 ID 可用于翻唱或融合。用 MIDI、图片或视频作为参考时，先导入素材并查到已完成的素材 ID，再为 **按描述生成歌曲** 选择 `acemusic-v1.1`，同时填入素材 ID 和原类型。以账号已开通的素材类型为准。[全部 12 个工具](https://github.com/AceDataCloud/ACEMusicDify/blob/main/CAPABILITIES.md) · [参考素材工作流示例](https://github.com/AceDataCloud/MediaDify/blob/main/examples/README.md)

## 常见问题

| 现象 | 排查方法 |
|---|---|
| 保存失败或返回 401/403 | 检查应用 Key、服务权限、有效期及上述 API 限制。若生成失败，同时检查余额。 |
| 参数错误、400 | 首跑填写提示词并选 `acemusic-v1.1`。使用参考素材时同时填自有素材 ID 和匹配的类型；翻唱和融合使用音轨 ID。 |
| 任务仍在处理 | 只在查询工作流中查询原 ID。任务查询免费。 |
| 429、超时或未收到任务 ID | 降低并发。再次生成之前，先通过 **查询任务历史** 确认原请求是否已受理，以免重复扣费。 |
| 音轨没有播放链接 | 查看任务状态和 `response.status`，使用已完成音轨的链接。需要支持时提供任务 ID。 |

插件把输入和 Key 发送给 Ace Data Cloud。生成歌曲、生成歌词及导入按当前服务价格计费。请使用有权处理的素材。[隐私说明](https://github.com/AceDataCloud/ACEMusicDify/blob/main/PRIVACY.md) · [API 文档](https://github.com/AceDataCloud/ACEMusicAPI) · [反馈问题](https://github.com/AceDataCloud/ACEMusicDify/issues) · dev@acedata.cloud
