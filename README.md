## Option 1 — Download and Run Manually

1. Download the script.
2. Extract the archive if needed.
3. Right-click the script and choose **Run as administrator**.

---

## Option 2 — Run Directly from URL (Without Downloading Manually)

Open **(Command Prompt / PowerShell) as Administrator** and run:

```bat
powershell -ExecutionPolicy Bypass -Command "$f=$env:TEMP+'\install.bat'; iwr https://raw.githubusercontent.com/Gabrax/GABCTX/refs/heads/main/win10_ctx.bat -OutFile $f; Start-Process $f -Wait; Remove-Item $f -Force"
```

## Troubleshooting Black Screen After Execution

### 1. Open Task Manager
Press:
```text
CTRL + SHIFT + ESC
```
### 2. Start a New Task
In Task Manager, click:
```text
File → Run new task
```
### 3. Restart Windows Explorer
Type:
```text
explorer.exe
```
Then press Enter

This will restart the Windows desktop and taskbar.
