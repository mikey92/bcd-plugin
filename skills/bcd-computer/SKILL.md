---
name: bcd-computer
description: Safely inspect and operate user-paired Mac, Windows, and Linux computers through BCD tools while respecting read-only defaults, folder roots, and explicit device permissions.
---

# Working on User-Paired Computers with BCD

1. **Discover online computers first**: Call `list_devices` to inspect connected computers, their operating system (`darwin`, `win32`, or `linux`), allowed permissions, and default status. Pass `deviceId` whenever multiple computers are connected.
2. **Prefer read-only inspection before modifications**: Inspect folders and files with `list_directory`, `search_files`, `search_content`, `stat_path`, and `read_multiple_files` before modifying or deleting anything.
3. **Match the operating system shell**: On Windows (`win32`), `run_command` executes Windows PowerShell 5.1 rather than bash. On macOS and Linux, `run_command` executes the user's POSIX shell.
4. **Isolate concurrent work**: When running multi-step work or working alongside other conversations, call `create_work_session` once and pass `workSessionId` on subsequent calls, including `copy_status`, `list_file_changes`, and `undo_file_change`.
5. **Respect destructive boundaries and permissions**: Only delete files (`remove_path`), delete workflows (`delete_workflow`, `delete_scheduled_workflow`), publish builds (`ios_testflight`), create external share or upload links (`share_file`, `upload_link`), or request permission changes (`allow_permission`) when explicitly requested by the user.
