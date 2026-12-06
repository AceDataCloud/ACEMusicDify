<!-- Generated from README.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# ACE Music for Dify

Source: [AceDataCloud/ACEMusicDify](https://github.com/AceDataCloud/ACEMusicDify). Contact: [dev@acedata.cloud](mailto:dev@acedata.cloud).

Package the plugin and import its local .difypkg under Plugins → Install → Local Package. Set the application API key on the ACE Music provider.

For a Marketplace installation, use the **ACE Music** tools in [Ace Media and Tools](https://marketplace.dify.ai/plugin/acedatacloud/ace_media). The independent author package can be installed under **Local Package** in workspaces that allow it.

```sh
python3 -m pip install -r requirements.txt
python3 scripts/fetch_icon.py
python3 -m unittest discover
dify plugin package . -o ../acemusic.difypkg
```

Get an [application API key](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen) with ACE Music access. On the **General Application** card, if no key is shown, select **Create API Key**, then copy the key shown. For a separate key, use **Manage Keys → Create**. For a dedicated application, use **Keys** to copy or create its key. Enter the raw key in the host's credential setting or server environment. Keep keys out of prompts, shared workflows and commits.

Saving credentials performs a read-only task-history check. The plugin sends requests to the fixed HTTPS endpoint at `api.acedata.cloud`; reference MP3 URLs are passed to that API for the requested import.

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
