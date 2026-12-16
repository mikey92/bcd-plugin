# BCD: Local Files, Documents, Screenshots, and Media

BCD connects your AI assistant to local files, Office/PDF documents, screenshots, clipboard text, and macOS video/audio clips on Mac, Windows, and Linux machines that you own and pair with your BCD account. Every paired machine connects outbound with no open inbound ports and starts read-only inside your chosen folders until you enable additional permissions in your dashboard.

- Website and documentation: https://bcd.snack-wrap.com
- Scoped Directory MCP endpoint: `https://bcd.snack-wrap.com/mcp?tools=directory` (Streamable HTTP with OAuth 2.0 and PKCE; 39 scoped tools)
- Full developer CLI/custom endpoint: `https://bcd.snack-wrap.com/mcp`
- Privacy policy: https://bcd.snack-wrap.com/privacy
- Terms of service: https://bcd.snack-wrap.com/terms
- Support: https://bcd.snack-wrap.com/support

## Supported tools (39 scoped operations, including send, delete, and access changes)

This plugin uses BCD's 39-tool Directory Profile for local files, documents, screenshots, clipboard, macOS media processing, and expiring share links. It excludes shell command execution, browser automation, and third-party app control, and every new computer starts **read-only**:

- **Inspect computers and search files**: List paired computers (`list_devices`), check OS and disk usage (`system_info`, `disk_usage`), list bounded user process names (`list_processes`), browse directories and metadata (`list_directory`, `stat_path`), search filenames and contents (`search_files`, `search_content`), read local files and PDFs with optional OCR (`read_file`, `read_multiple_files`), check operation outcomes (`check_operation`), and isolate concurrent tasks in a work session (`create_work_session`, `get_work_session`, `list_work_sessions`).
- **Create, edit, organize, and undo files and documents**: Write and edit text/code/Office files (`write_file`, `edit_block`, `edit_docx`, `edit_spreadsheet`), generate PDFs (`write_pdf`), create folders (`make_directory`), move or copy files (`move_path`, `copy_path`, `copy_status`), and inspect or undo recent file changes (`list_file_changes`, `undo_file_change`).
- **Delete files or folders (`delete`)**: Delete specified files or folders within allowed roots (`remove_path`) when explicitly requested by the user.
- **Screenshots, clipboard, and macOS video/audio**: Capture a screenshot (`screenshot`), read or write clipboard text (`read_clipboard`, `write_clipboard`), and inspect, extract frames from, transcribe, or edit local video/audio files on macOS (`video_info`, `video_frames`, `video_transcribe`, `video_edit`, `video_status`, `video_cancel`).
- **Share files and send feedback (`send`)**: Create temporary expiring download links for a chosen file (`share_file`) or upload links into an allowed folder (`upload_link`), and send user-approved bug reports or feature feedback to the BCD team (`send_feedback`).
- **Manage workspace permissions (`change access`)**: Request turning on `write`, `ui`, or `clipboard` permissions on your own computer (`allow_permission`), which returns a dashboard approval link and never modifies a machine shared by a teammate.
- **No payments or publishing (`pay`, `publish`)**: BCD does not make payments, transfer money or financial assets, or publish builds/content externally.

## Setup

1. Create a free account at https://bcd.snack-wrap.com/signup.
2. Open https://bcd.snack-wrap.com/dashboard and follow the installation guide for macOS, Windows, or Linux to pair your computer and select allowed folders.
3. Connect the BCD plugin (`https://bcd.snack-wrap.com/mcp?tools=directory`) in your AI assistant and sign in via OAuth.
4. Enable only the permissions (`write`, `ui`, `clipboard`) and folder roots you need in https://bcd.snack-wrap.com/dashboard.

## Data handling and plans

Tool payloads pass through the BCD relay in memory to reach your paired computer; usage telemetry records metadata only and never stores file contents, file paths, or clipboard contents (see https://bcd.snack-wrap.com/privacy).

The Free plan covers one machine and 7,500 tool calls per month (new accounts include a two-week Personal trial for up to 3 machines). Paid plans add more machines, unlimited monthly calls, and team sharing: https://bcd.snack-wrap.com/pricing.

## License

This plugin package is licensed under the MIT License (see `LICENSE`).
