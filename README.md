# BCD: Remote Computer Control

BCD connects your AI assistant to Mac, Windows, and Linux computers that you own and pair with your BCD account. Install the lightweight BCD agent on your computer (outbound connection only, with no open inbound ports), approve the computer in your BCD dashboard, and work with your files, terminal, documents, and native desktop applications from desktop or mobile.

- Website and documentation: https://bcd.snack-wrap.com
- Remote MCP server endpoint: `https://bcd.snack-wrap.com/mcp` (Streamable HTTP with OAuth 2.0 and PKCE)
- Privacy policy: https://bcd.snack-wrap.com/privacy
- Terms of service: https://bcd.snack-wrap.com/terms
- Support: https://bcd.snack-wrap.com/support

## What BCD tools can do (including send, publish, delete, and access changes)

Every newly paired computer starts **read-only** by default. Actions that modify data, run processes, control UI, or share files require explicit permissions granted by the computer's owner:

- **Read, create, and edit files and documents**: Browse folders, search filenames and text, read images, PDFs (with optional OCR), Word documents (`.docx`), and Excel workbooks (`.xlsx`), and write or edit files in place with retained undo history (`undo_file_change`).
- **Delete files and workflows (`delete`)**: Delete files or folders on an authorized computer (`remove_path`), delete saved workflows (`delete_workflow`), and stop or delete scheduled workflow runs (`delete_scheduled_workflow`) when requested by the user.
- **Run commands, native apps, and video tools**: Execute shell commands and long-running background processes (`run_command`, `start_process`), inspect disk usage and running processes, capture screenshots, read or write the clipboard, view or control a Mac via an owner-authenticated live screen link (`screen_view`), edit or transcribe local video/audio files on macOS, and interact with native Mac and Windows desktop windows via accessibility APIs (`app_*`, password fields excluded).
- **Build and publish iOS apps (`publish`)**: Build and test Xcode schemes on a Mac, drive iOS simulators, archive builds, and upload/publish iOS builds to App Store Connect for TestFlight (`ios_testflight`) using an App Store Connect API key stored locally on that Mac.
- **Share files, send notifications, and message agents (`send`)**: Generate temporary expiring download links for a specific file (`share_file`) or upload links into a chosen folder (`upload_link`) routed directly while the computer is online; queue a tool call for an offline computer (`queue_task`) or schedule saved workflows (`schedule_workflow`), which can send status emails to the account owner; exchange messages across AI agents on the same BCD account (`list_agents`, `send_message`, `check_inbox`) and register an HTTPS wake webhook (`set_wake_webhook`); and send user-approved bug reports or feature requests to the BCD team (`send_feedback`).
- **Manage device permissions (`change access`)**: Request or enable a device permission on the owner's computer (`allow_permission`), which returns a BCD dashboard approval link (or confirms a permission just refused in the current session) and never applies to a computer shared by a teammate.
- **No payments (`pay`)**: BCD does not process payments or transfer money, cryptocurrency, or financial assets on a user's behalf.

## Setup

1. Create a free account at https://bcd.snack-wrap.com/signup.
2. Install the BCD agent on your computer and approve it in your browser:
   - macOS or Linux (Terminal): `curl -fsSL https://bcd.snack-wrap.com | bash`
   - Windows (PowerShell): `irm https://bcd.snack-wrap.com/install.ps1 | iex`
3. Connect the BCD plugin or `https://bcd.snack-wrap.com/mcp` in your AI assistant and sign in via OAuth.
4. Enable only the device permissions (`write`, `process`, `ui`, `clipboard`, `screen`) and folder roots you want in https://bcd.snack-wrap.com/dashboard.

## Data handling and plans

Tool payloads pass through the BCD relay in memory to reach your paired computer; usage telemetry records metadata only and never stores file contents, file paths, command text, output, clipboard data, or screenshots (full details at https://bcd.snack-wrap.com/privacy).

The Free plan covers one computer and 7,500 tool calls per month (new accounts include a two-week Personal trial for up to 3 computers). Paid plans add more computers, unlimited monthly calls, and team sharing: https://bcd.snack-wrap.com/pricing.

## License

This plugin package is licensed under the MIT License (see `LICENSE`).
