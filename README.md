# BCD: Workspace Files, Documents, and Build Tools

BCD connects your AI assistant to files, Office/PDF documents, and developer build toolchains on Mac, Windows, and Linux machines that you pair with your BCD account. Every paired machine connects outbound with no open inbound ports and starts read-only inside your chosen folders until you enable additional permissions in your dashboard.

- Website and documentation: https://bcd.snack-wrap.com
- Remote MCP server endpoint: `https://bcd.snack-wrap.com/mcp` (Streamable HTTP with OAuth 2.0 and PKCE)
- Privacy policy: https://bcd.snack-wrap.com/privacy
- Terms of service: https://bcd.snack-wrap.com/terms
- Support: https://bcd.snack-wrap.com/support

## Supported tools (including send, publish, delete, and access changes)

BCD provides structured tools for local files, documents, developer builds, and media processing. It is not an open-ended website, phone, or screen automation agent, and every new workspace starts **read-only**:

- **Read, create, and edit files and documents**: List directories, search filenames and file contents, read images, PDFs (with optional OCR), Word documents (`.docx`), and Excel spreadsheets (`.xlsx`), and write or edit files with retained undo history (`undo_file_change`).
- **Delete files and workflows (`delete`)**: Delete specified files or folders within allowed roots (`remove_path`), delete saved workflows (`delete_workflow`), and stop or delete scheduled workflow runs (`delete_scheduled_workflow`) when requested by the user.
- **Developer builds, shell commands, and local video processing**: Run terminal build/test commands and background dev processes (`run_command`, `start_process`), check disk space and process lists, read/write clipboard text, fetch public HTTP documentation without cookies (`read_url`), and transcribe or cut/join local video and audio files on macOS (`video_*`).
- **Build and publish iOS apps (`publish`)**: Compile and test Xcode schemes on a Mac (`ios_build`, `ios_test`), archive builds (`ios_archive`), and upload/publish builds to App Store Connect for TestFlight (`ios_testflight`) using an App Store Connect API key stored on that Mac.
- **Share files, send notifications, and message workspace agents (`send`)**: Create temporary expiring download links for a chosen file (`share_file`) or upload links into a folder (`upload_link`); schedule saved workflows (`schedule_workflow`) or queue a call for an offline machine (`queue_task`) with optional email status notifications to the account owner; exchange messages across AI sessions on the same BCD account (`list_agents`, `send_message`, `check_inbox`) with optional HTTPS wake webhooks (`set_wake_webhook`); and send user-approved bug reports or feature feedback to the BCD team (`send_feedback`).
- **Manage workspace permissions (`change access`)**: Request or enable a workspace permission (`allow_permission`), which returns a dashboard approval link (or confirms a permission just refused in the current session) and never modifies a machine shared by a teammate.
- **No payments (`pay`)**: BCD does not make payments or transfer money, cryptocurrency, or financial assets.

## Setup

1. Create a free account at https://bcd.snack-wrap.com/signup.
2. Open https://bcd.snack-wrap.com/dashboard and follow the installation guide for macOS, Windows, or Linux to pair your workspace and select allowed folders.
3. Connect the BCD plugin or `https://bcd.snack-wrap.com/mcp` in your AI assistant and sign in via OAuth.
4. Enable only the permissions (`write`, `process`, `clipboard`) and folder roots you need in https://bcd.snack-wrap.com/dashboard.

## Data handling and plans

Tool payloads pass through the BCD relay in memory to reach your paired workspace; usage telemetry records metadata only and never stores file contents, file paths, command text, output, or clipboard contents (see https://bcd.snack-wrap.com/privacy).

The Free plan covers one machine and 7,500 tool calls per month (new accounts include a two-week Personal trial for up to 3 machines). Paid plans add more machines, unlimited monthly calls, and team sharing: https://bcd.snack-wrap.com/pricing.

## License

This plugin package is licensed under the MIT License (see `LICENSE`).
