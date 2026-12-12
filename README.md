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
How to Use
Basic
Run Whisper-Academy.exe
The scan starts automatically - it reads PowerShell files from common folders
Results appear in the Scanner tab with risk scores
Manual Scan
Click Scan now to start a new scan
Click Add folder to select a different folder
Analyze a Script
Go to the Parser tab
Paste or type a PowerShell script/one-liner
Click Analyze - it tokenizes and lists commands, strings, variables
Deobfuscate
In the Parser tab, after analyzing, click Decode
This decodes base64, char codes, hex escapes and backticks
Output
Suspicious files appear in the Suspicious files list
Click a file to see details and risk score
Scores: 0-3 QUIET, 4-11 LEAD, 12-27 SUSPICIOUS, 28+ HIGH RISK
Fileless orbdiff
This tool does not require fileless orbdiff - all parsing happens locally
No scripts are ever executed
Results stay on your machine
