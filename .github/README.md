<!-- Generated from README.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# ACE Music for Dify

[Simplified Chinese](README_zh_Hans.md)

Source: [AceDataCloud/ACEMusicDify](https://github.com/AceDataCloud/ACEMusicDify). Contact: [dev@acedata.cloud](mailto:dev@acedata.cloud).

Generate songs and lyrics, import reference assets, and retrieve completed tracks in Dify.

For a Marketplace installation, use the **ACE Music** tools in [Ace Media and Tools](https://marketplace.dify.ai/plugin/acedatacloud/ace_media). The independent author package can be installed under **Local Package** in workspaces that allow it.

## Setup

1. Download the `.difypkg` from [GitHub Releases](https://github.com/AceDataCloud/ACEMusicDify/releases) and open **Plugins → Install → Local Package**. For the Marketplace version, install Ace Media and Tools instead.
2. Get an [application API key](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen) with ACE Music access. In **General Application**, select **Create API Key** if needed, then copy the key. Use **Manage Keys → Create** for a separate restricted key.
3. Open **Integrations → Tools → ACE Music** or **Ace Media and Tools**, and enter the raw key in the provider's credential field. Keep it out of prompts, shared workflows, and commits. Dify needs outbound HTTPS access to `api.acedata.cloud`.

Saving credentials for the standalone plugin reads task history. The plugin sends your key and chosen inputs to Ace Data Cloud. [Privacy policy](https://github.com/AceDataCloud/ACEMusicDify/blob/main/PRIVACY.md)

## Usage

| Action | Inputs or result |
| --- | --- |
| Create song from idea | Prompt and optional model. To use a reference with v1.1, supply its asset ID and type together. |
| Import reference asset | MIDI, image or video type and a public HTTPS URL. Save the import task ID, then take the asset ID from its successful result. Availability depends on the enabled type. |
| Get / list reference assets | Free authenticated lookup by asset ID, or paginated history with an optional type filter. |
| Create song from lyrics | Lyrics, style and title. |
| Import reference MP3 | Public HTTPS MP3 URL. Save the delivered track ID. |
| Cover a track | One owned track ID, lyrics and style. |
| Blend two tracks | Two distinct compatible owned track IDs, lyrics and style. |
| Generate lyrics | Prompt and optional style. Returns lyrics or a pending task ID. |
| Retrieve task / multiple tasks | Use the original task IDs. |
| List task history | Optional page and items per page. |

Audio creation, reference import and writing lyrics are separately priced. Use the creation tool once, save its `task_id`, then retrieve the same task. If the connection breaks before a task ID arrives, inspect task history before resubmitting. The task state and `response` carry completion and partial failures. A partial result can contain one usable track. Play delivered tracks from `response.data[].audio_url`. Read [ACE Music API documentation](https://github.com/AceDataCloud/ACEMusicAPI) and [current pricing](https://platform.acedata.cloud/services/024e09b4-52cf-5e98-a91a-efedf43104c4?utm_source=github&utm_medium=referral&utm_campaign=evergreen).
