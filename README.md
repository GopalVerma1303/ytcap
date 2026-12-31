# ytcap

Save the captions of a YouTube video as Markdown, plain text or SRT, with or without timestamps. The script asks for what it needs and saves the files in the folder where you run it.

## Requirements

1. macOS or Linux with `bash`, or Windows with Git Bash or WSL (see [Windows](#windows))
2. [yt-dlp](https://github.com/yt-dlp/yt-dlp)
3. [ffmpeg](https://ffmpeg.org)

On macOS, install both tools with Homebrew:

```bash
brew install yt-dlp ffmpeg
```

## Installation

Run these commands from the folder that contains the script:

```bash
mkdir -p ~/.local/bin
cp ytcap ~/.local/bin/ytcap
chmod +x ~/.local/bin/ytcap
```

`~/.local/bin` must be in your `PATH`. If your terminal says `command not found`, add this line to `~/.zshrc` and open a new terminal:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### Windows

The script needs `bash`, so it does not run directly in PowerShell or Command Prompt. Use Git Bash:

1. Install [Git for Windows](https://git-scm.com), which includes Git Bash.
2. In PowerShell, install both tools:

   ```powershell
   winget install yt-dlp.yt-dlp Gyan.FFmpeg
   ```

3. Open a new Git Bash window in the folder that contains the script, then run:

   ```bash
   mkdir -p ~/bin
   cp ytcap ~/bin/ytcap
   ```

Git Bash normally has `~/bin` in its `PATH`, so you can now run `ytcap` from any folder in Git Bash.

With WSL, follow the main steps above instead. Install yt-dlp and ffmpeg inside WSL, and add the `PATH` line to `~/.bashrc` instead of `~/.zshrc`.

## Usage

Go to the folder where you want the captions, then run:

```bash
ytcap
```

You can also pass the link directly to skip the first question:

```bash
ytcap "https://youtu.be/VIDEO_ID"
```

The script asks these questions. Press Enter to accept a default.

| Question                      | Choices                                                                                      | Default |
| ----------------------------- | -------------------------------------------------------------------------------------------- | ------- |
| YouTube URL                   | Any video link                                                                               | None    |
| Caption language              | A language code, such as `en` or `hi`                                                        | `en`    |
| What to save                  | 1. Without timestamps<br>2. With timestamps<br>3. Both, as two files<br>4. SRT subtitle file | 1       |
| File type (not asked for SRT) | 1. Markdown<br>2. Plain text                                                                 | 1       |

## Output

Files are named after the video title and the language:

| Choice             | File name                        |
| ------------------ | -------------------------------- |
| Without timestamps | `Video title.en.md`              |
| With timestamps    | `Video title.en (timestamps).md` |
| SRT                | `Video title.en.srt`             |

Plain text files end in `.txt` instead of `.md`. With timestamps, each line starts with its time:

```text
[00:00:04] welcome back to the channel
[00:00:07] today we are looking at captions
```

## How it works

1. It downloads the auto-generated captions with yt-dlp, without the video. If there are none, it tries the captions added by the uploader.
2. It converts them to SRT in a temporary folder, which is deleted at the end.
3. It removes the caption numbers, the repeated lines and, unless you asked for them, the timestamps. The SRT option skips this step.
4. It asks before replacing a file that already exists.

## Limitations

1. Auto-generated captions can mishear words and often have little punctuation.
2. If the same line is really spoken twice in a row, the text versions keep it only once.
3. It handles one video at a time, not whole playlists.

## Troubleshooting

| Problem                                  | What to do                                                                                        |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `No captions in 'en'`                    | Run `yt-dlp --list-subs "VIDEO_URL"` to see the available languages, then try one of those codes. |
| `Missing yt-dlp` or `Missing ffmpeg`     | Run `brew install yt-dlp ffmpeg` on macOS, or `winget install yt-dlp.yt-dlp Gyan.FFmpeg` on Windows. |
| Error 429, or "confirm you're not a bot" | YouTube is limiting your requests. Wait a while and try again.                                    |
| Other download errors                    | Run `brew upgrade yt-dlp` on macOS, or `winget upgrade yt-dlp.yt-dlp` on Windows, because YouTube changes often break older versions. |
| `$'\r': command not found` on Windows     | Git changed the line endings. Run `sed -i 's/\r$//' ~/bin/ytcap`.                                 |
