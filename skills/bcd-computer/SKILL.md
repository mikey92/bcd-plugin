---
name: bcd-computer
description: Safely inspect and manage files, PDF/Word/Excel documents, developer builds, and local workflows on user-paired Mac, Windows, and Linux workspaces through BCD while respecting read-only defaults, folder roots, and explicit permissions.
---

# Managing Files, Documents, and Builds with BCD

1. **Check connected workspaces first**: Call `list_devices` to inspect paired Mac, Windows, or Linux workspaces, their operating system (`darwin`, `win32`, or `linux`), allowed folder roots, and enabled permissions. Pass `deviceId` when multiple machines are paired.
2. **Inspect before editing or deleting**: Use `list_directory`, `search_files`, `search_content`, `stat_path`, and `read_multiple_files` before writing, editing, or deleting files.
3. **Use the target OS shell**: On Windows (`win32`), `run_command` runs Windows PowerShell 5.1. On macOS and Linux, `run_command` runs the POSIX shell.
4. **Isolate concurrent sessions**: Call `create_work_session` once for multi-step edits or builds and pass `workSessionId` to subsequent file, process, copy, and undo calls (`copy_status`, `list_file_changes`, `undo_file_change`).
5. **Require explicit user intent for write, delete, publish, or share actions**: Only delete files (`remove_path`), delete workflows (`delete_workflow`, `delete_scheduled_workflow`), upload TestFlight builds (`ios_testflight`), create temporary file links (`share_file`, `upload_link`), or request permission changes (`allow_permission`) when explicitly requested by the user.
