# ACE Music tools for Dify

| Tool in Dify | Tool ID | When to use it |
|---|---|---|
| Create song from idea | `acemusic_generate` | Create a song from a prompt. For reference media, pair the owned asset ID and original type and choose `acemusic-v1.1`. |
| Create song from lyrics | `acemusic_custom` | Create a song from lyrics, style and a title. |
| Import reference MP3 | `acemusic_upload` | Submit a public HTTPS MP3 URL and retrieve the import task to get its track ID. |
| Cover a track | `acemusic_cover` | Provide one owned track ID, lyrics and style. |
| Blend two tracks | `acemusic_mashup` | Provide two distinct compatible owned track IDs, lyrics and style. |
| Generate lyrics | `acemusic_lyrics` | Write lyrics from a prompt and optionally a style. If it returns a task ID, look up that task. |
| Retrieve task | `acemusic_retrieve` | Query the original task ID. Use `result.response` for completed audio, lyrics or an imported asset. |
| Retrieve multiple tasks | `acemusic_batch` | Query up to 100 original task IDs, one per line. |
| List task history | `acemusic_history` | Look for a submitted task and paginate recent history. |
| Import reference asset | `acemusic_upload_asset` | Import a public HTTPS MIDI, image or video where available. Retrieve the original import task for the completed asset ID and type. |
| Get reference asset | `acemusic_get_asset` | Find the original type and details of an asset you already own. |
| List reference assets | `acemusic_list_assets` | Browse your imported assets with paging and an optional type filter. |

Music and asset imports return task IDs. A completed import returns a track or asset ID inside the result. Save each ID with its purpose so a later workflow selects the right input.

[Song and track API](https://github.com/AceDataCloud/ACEMusicAPI) · [Task retrieval and states](https://github.com/AceDataCloud/ACEMusicAPI/blob/main/tasks.md) · [Reference assets](https://github.com/AceDataCloud/ACEMusicAPI/blob/main/assets.md)
