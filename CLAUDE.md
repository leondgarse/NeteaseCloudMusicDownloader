# CLAUDE.md

Personal scripts for downloading / renaming / organizing Netease Cloud Music songs. Usage is in README.md.

## Environment
- Use the default Python env already set up in the shell (`~/.zshrc` / `~/.bashrc`); don't hardcode a virtualenv. Usually run from `~/Music`, e.g. `python ~/workspace/NeteaseCloudMusicDownloader/netease_refresh_by_playlist.py Netease`.
- Login cookies are cached in `netease_rename_cookie.pkl` (do not commit or print it).

## Scripts
- `netease_rename.py`: core lib — song info lookup, login (`Requsets_with_login`), ID3 tagging, `generate_target_file_name`. With `--song_id_list` it only prints names.
- `netease_refresh_by_playlist.py`: move / download playlist songs from `<source_path>` into `<dist_path>` (default `Netease_refreshed`).
- `netease_download_playlist.py`: download functions.
- `netease_cloud_match.py`: bind cloud-drive uploads to playlist songs.

## File naming rule
- Our output names are `<artist> - <title>.mp3` via `generate_target_file_name`: `/ : ? !` -> space, `"` removed, `\xa0` -> space.
- Local files from other tools differ (`: / "` removed, `!` and `\xa0` kept, artists truncated to 3). Match local files with the alphanumeric-only key (`find_source_by_normalized_name`), never by exact sanitized name.

## Netease API notes
- Endpoint references: `~/workspace/netease-cloud-music-dl`, then `~/workspace/musicbox`.
- There is no API to edit / rename cloud-drive song info (the official client can't either) — don't re-propose it.

## Working rules
- Scripts move, delete and download real files under `~/Music` and hit the user's real Netease account. Test matching logic against empty copies of file names in a scratch dir; ask before running scripts on real music folders or calling write endpoints.
