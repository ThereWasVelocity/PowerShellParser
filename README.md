# PowerShellParser
Whisper Academy
A GUI tool that parses PowerShell scripts to detect fileless bypass techniques without executing anything.

Features
Scans PowerShell files from Desktop, Downloads, Documents, and %APPDATA%\Microsoft\Windows\PowerShell\Temp
Detects suspicious patterns with risk scoring (QUIET/LEAD/SUSPICIOUS/HIGH RISK)
Parses and deobfuscates scripts (base64, char codes, hex escapes, backticks)
Dark themed interface with animated starfield background
Custom title bar with gold accents and pulsing dot
Loading screen with golden spiral particles
Build
Uses csc.exe v4.0.30319
Output: dist/Whisper-Academy.exe
C# 4/5 compatible (no interpolation, ?., nameof)
