---
name: bcd-computer
description: Safely inspect and manage local files, PDF/Word/Excel documents, screenshots, clipboard text, and macOS video/audio clips on user-paired Mac, Windows, or Linux computers through BCD while respecting read-only defaults, folder roots, and explicit permissions.
---

# Managing Local Files, Documents, and Media with BCD

1. **Check connected computers first**: Call `list_devices` to inspect paired Mac, Windows, or Linux computers, their operating system (`darwin`, `win32`, or `linux`), allowed folder roots, and enabled permissions. Pass `deviceId` when multiple machines are paired.
2. **Inspect before editing or deleting**: Use `list_directory`, `search_files`, `search_content`, `stat_path`, and `read_multiple_files` before writing, editing, or deleting files.
3. **Isolate concurrent sessions**: Call `create_work_session` once for multi-step file or document edits and pass `workSessionId` to subsequent file, copy, and undo calls (`copy_status`, `list_file_changes`, `undo_file_change`).
4. **Use dedicated Office, PDF, and media tools**: Use `edit_docx`, `edit_spreadsheet`, `write_pdf`, and on macOS `video_info`, `video_frames`, `video_transcribe`, `video_edit`, `video_status`, and `video_cancel` for structured document and media tasks.
5. **Require explicit user intent for delete, share, or access actions**: Only delete files or folders (`remove_path`), create temporary file links (`share_file`, `upload_link`), or request `write`, `ui`, or `clipboard` permission links (`allow_permission`) when explicitly requested by the user.
