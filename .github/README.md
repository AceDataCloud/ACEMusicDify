<!-- Generated from README.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# ACE Music for Dify

Create songs from an idea or your own lyrics, and use a reference track or media asset to guide the next song.

[Simplified Chinese](README_zh_Hans.md) · [Service and pricing](https://platform.acedata.cloud/services/024e09b4-52cf-5e98-a91a-efedf43104c4?utm_source=github&utm_medium=referral&utm_campaign=evergreen)

> **Create your first song.** Install Ace Media and Tools from the Marketplace and configure your Ace API key. Import [Create a song](https://raw.githubusercontent.com/AceDataCloud/MediaDify/v0.2.11/examples/ace-music-quickstart.dify.yml) and [Retrieve the task](https://raw.githubusercontent.com/AceDataCloud/MediaDify/v0.2.11/examples/ace-music-task-lookup.dify.yml) in Studio. Run creation once, then look up its `task_id`. Play the links in `task_result.response.data[].audio_url`. For the standalone plugin, use the local-package templates below.

## 1. Install ACE Music

### Install from Dify Marketplace

Open [Ace Media and Tools](https://marketplace.dify.ai/plugin/acedatacloud/ace_media) in Dify Marketplace, select **Install**, and choose your workspace. Use its **ACE Music** tools in Dify.

### Install a local package

If your workspace allows local packages, download the `.difypkg` from [GitHub Releases](https://github.com/AceDataCloud/ACEMusicDify/releases/latest). In Dify, choose **Plugins → Install Plugins → Local Package** and upload the file. Dify shows this package as the standalone **ACE Music** tool plugin.

Configure the credential in the plugin you installed and use the workflows for that plugin.

## 2. Get an API key

1. Sign in to [Ace Data Cloud Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen). If the card is missing, select **Initialize General Application**.
2. On **General Application**, select **Create API Key** if needed, then copy the key. An application key must have access to ACE Music. Select **Manage Keys → Create** to create a separate key for Dify.

![Copy a key or open Manage Keys](https://raw.githubusercontent.com/AceDataCloud/SunoDify/8d3d03570e73324220f111f7fe343da0792a8071/_assets/tutorial/get-api-key-en.png)

3. For a separate key, choose a name and set expiration or usage limits as needed. With **Allowed APIs** enabled, allow `/acemusic/audios` and `/acemusic/tasks` for the first workflow. Also allow `/v1/models` if you use Ace Media and Tools, `/acemusic/lyrics` for lyrics, and `/acemusic/assets` for reference assets.

![Create a separate application key](https://raw.githubusercontent.com/AceDataCloud/SunoDify/8d3d03570e73324220f111f7fe343da0792a8071/_assets/tutorial/create-api-key-en.png)

## 3. Authorize the tool in Dify

Open **Integrations → Tools**, select **ACE Music** or **Ace Media and Tools**, then open **API Key Authorization Configuration**. Give the credential a name, paste the raw application key into **Ace Data Cloud Bearer Token**, choose who can use it, then select **Save**. Paste the key string without the `Bearer ` prefix or quotation marks. Keep it in Dify's credential settings.

ACE Music checks task history on Save. Ace Media and Tools reads the model catalog on Save. Dify needs outbound HTTPS access to `api.acedata.cloud`.

## 4. Create your first song

In **Studio**, create a **Workflow**. Connect **Start → Create song from idea → Output**, choose `acemusic-v1.1` for **Model**, and enter this example in **Music or lyrics idea**.

```text
A gentle acoustic folk song about coming home at sunrise, with an intimate vocal and warm guitars.
```

![Song creation node settings in Dify](https://raw.githubusercontent.com/AceDataCloud/ACEMusicDify/main/_assets/tutorial/create-song.png)

Leave the reference asset fields empty for this first song. Keep **Retry on Failure** off on the creation node. Map its `task_id` (String) to **Output**, then run the workflow once and copy the returned ID. This submits one paid generation request.

| Installed plugin | Create once | Check the same task |
|---|---|---|
| Ace Media and Tools | [Create your first song](https://raw.githubusercontent.com/AceDataCloud/MediaDify/v0.2.11/examples/ace-music-quickstart.dify.yml) | [Retrieve a song task](https://raw.githubusercontent.com/AceDataCloud/MediaDify/v0.2.11/examples/ace-music-task-lookup.dify.yml) |
| ACE Music local package | [Create your first song](https://raw.githubusercontent.com/AceDataCloud/ACEMusicDify/v0.2.7/docs/quickstart.dify.yml) | [Retrieve a song task](https://raw.githubusercontent.com/AceDataCloud/ACEMusicDify/v0.2.7/docs/task-lookup.dify.yml) |

In Studio, choose **Create App → Import DSL File** for each YAML file. Select your saved Dify credential on the tool node before running.

## 5. Retrieve and play the result

In a second workflow, connect **Start → Retrieve task → Output**. Add a String input named `task_id` in Start and select it using the variable picker in **Task ID**. Map **Retrieve task → result** to an Object output named `task_result`.

Enter the ID from the creation run. If `task_result.state` still shows a processing state, wait and run only the lookup workflow again. A successful song generation normally delivers two candidates. Play the URLs in `task_result.response.data[].audio_url`. For `partial_failed`, the same list can contain a playable candidate.

Open **Detail → Output** in Test Run to see the complete output object.

![Dify task lookup output with an example audio URL](https://raw.githubusercontent.com/AceDataCloud/ACEMusicDify/main/_assets/tutorial/task-output.png)

A completed lookup has this shape, with example IDs and URLs.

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

## More ways to create

Use **Create song from lyrics** when you already have lyrics, a style and a title. **Import reference MP3** returns a track ID you can use for covers or blends. For MIDI, image or video references, import the asset first, check the import task, then pass the completed asset's ID and matching type to **Create song from idea** with `acemusic-v1.1`. Check availability for your reference type. [All 12 tools](https://github.com/AceDataCloud/ACEMusicDify/blob/main/CAPABILITIES.md) · [Reference workflow examples](https://github.com/AceDataCloud/MediaDify/blob/main/examples/README.md)

## Troubleshooting

| What you see | What to check |
|---|---|
| Save fails or returns 401/403 | Check the raw application key, service access, expiration and the Allowed APIs listed above. Check account balance if generation fails. |
| Invalid parameter / 400 | For the first song, supply a prompt and choose `acemusic-v1.1`. With references, supply an owned asset ID and its matching type together. For a cover or blend, use track IDs. |
| Task is still running | Query the original ID in the lookup workflow. Task lookup is free. |
| 429, timeout or no new task ID | Reduce concurrency. Check **List task history** before repeating creation to avoid a duplicate charge. |
| A track has no audio URL | Check the original task's state and `response.status`. Open available links from completed tracks and pass the task ID to support if needed. |

The plugin sends inputs and the key to Ace Data Cloud. Generation, lyrics and imports follow current service pricing. Use source material you are authorized to process. [Privacy](https://github.com/AceDataCloud/ACEMusicDify/blob/main/PRIVACY.md) · [API documentation](https://github.com/AceDataCloud/ACEMusicAPI) · [Report a problem](https://github.com/AceDataCloud/ACEMusicDify/issues) · dev@acedata.cloud
