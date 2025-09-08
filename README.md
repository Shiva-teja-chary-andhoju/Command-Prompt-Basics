# Command-Prompt-Basics

# Windows Command Prompt: Essential Commands

This guide covers essential commands for navigating and managing files and directories in the Windows Command Prompt. Use these commands to efficiently work with the file system.

**Note**: The default directory when opening Command Prompt is typically `C:\Users\<your_username>`. Commands are case-insensitive.

---

## Enabling File Name Extensions in File Explorer

To display file extensions in Windows File Explorer:

1. Open File Explorer.
2. Go to **View** > **Show** > **Hidden items**.

---

## Command Prompt Navigation and Autocompletion

- Use the **Tab** key to auto-complete file and folder names while typing commands.
- Press **Tab** repeatedly to cycle through matching names.
- Use **Shift + Tab** to cycle backward.
- **Up Arrow (↑)**: Retrieves the previous command you typed. Keep pressing to scroll back through your command history.
- **Down Arrow (↓)**: Moves forward in the command history if you've gone back using the up arrow.

---

## Getting Help for Commands

To learn more about any command, append `/?` to it:

```cmd
dir /?
```

This displays detailed help, including syntax and options.

---

## Essential Commands

### Clear the Screen

Clears the Command Prompt screen:

```cmd
cls
```

### List Directory Contents

Displays files and folders in the current directory:

```cmd
dir
```

List contents of a specific directory:

```cmd
dir downloads
```

### Change Directory (Navigate)

Move to a subdirectory (forward):

```cmd
cd downloads
cd "python projects - 2025"
```

Move to the parent directory (backward):

```cmd
cd ..
```

Move multiple levels up:

```cmd
cd ..\..
```

Go to the root of the current drive:

```cmd
cd \
```

Switch to a different drive (e.g., from C: to D:):

```cmd
d:
```

### Delete Files

Delete a single file:

```cmd
del filename
```

Delete a file in a specific folder:

```cmd
del foldername\filename
```


### Delete Directories

Remove an empty directory:

```cmd
rmdir foldername
rd foldername
```

Remove a directory and its contents (including subdirectories):

```cmd
rmdir /s foldername
```

Remove a directory and its contents without confirmation:

```cmd
rmdir /s /q foldername
```

- `/s`: Deletes the directory and all its subdirectories and files.
- `/q`: Quiet mode; suppresses confirmation prompts.

### Create a Directory

Create a new directory:

```cmd
mkdir foldername
md foldername
```

### Create a File

Create a text file with content:

```cmd
echo Hello, world! > hello.txt
```

Append text to an existing file:

```cmd
echo More text >> hello.txt
```

Create an empty file:

```cmd
type nul > emptyfile.txt
```

### Move Files or Folders

Move a file or folder to another location:

```cmd
move source_fileorfoldername destination_path
```

Examples:

```cmd
move projects.zip C:\Users\username\downloads
move "sales final" C:\Users\username\downloads
```

### Rename Files or Folders

Rename a file or folder:

```cmd
ren oldname newname
move oldname newname
```

Move renames the file if source and destination are same.

Examples:

```cmd
ren "sales final" sales
move "sales final" sales
```

---

## Additional Useful Commands

### Display Current Directory

Show the current working directory:

```cmd
cd
```

### List All Drives

Display available drives:

```cmd
wmic logicaldisk get caption
```

### Copy Files

Copy a file to another location:

```cmd
copy source destination
```

Example:

```cmd
copy document.txt C:\Users\username\backup
```

### Copy Directories

Copy a directory and its contents:

```cmd
xcopy source destination /e
```

- `/e`: Copies directories, subdirectories, and empty directories.

Example:

```cmd
xcopy projects C:\Users\username\backup /e
```

### Display File Contents

View the contents of a text file:

```cmd
type filename
```

Example:

```cmd
type hello.txt
```

### Check Disk Space

Display disk space usage for the current drive:

```cmd
chkdsk
```

### Find Files or Folders

Search for a file in the current directory and subdirectories:

```cmd
dir "search_term" /s
```

Example:

```cmd
dir document.txt /s
```

```cmd
dir *.sql /s
```

```cmd
dir downloads /s
```

### Display System Information

Show system details (e.g., OS, CPU, memory):

```cmd
systeminfo
```

### Exit Command Prompt

Close the Command Prompt window:

```cmd
exit
```

```cmd
exit()
```

---

## Notes

- **Paths with Spaces**: Enclose paths containing spaces in double quotes (e.g., `"python projects - 2025"`).
- **Relative vs. Absolute Paths**:
  - Relative: `cd downloads` (relative to current directory).
  - Absolute: `cd C:\Users\username\downloads` (full path from root).
- **Wildcards**:
  - `*`: Matches any characters (e.g., `del *.txt` deletes all `.txt` files).
  - `?`: Matches a single character (e.g., `del file?.txt` matches `file1.txt`, `file2.txt`, etc.).
- **Case Sensitivity**: Command Prompt commands and file names are not case-sensitive.

---
