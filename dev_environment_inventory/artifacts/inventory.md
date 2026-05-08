# Development Environment Inventory

## Python Pip Packages (Clean Image Baseline)
| Paket | Versiyon |
|-------|----------|
| attrs | 25.4.0 |
| beautifulsoup4 | 4.14.3 |
| certifi | 2026.2.25 |
| cffi | 2.0.0 |
| et_xmlfile | 2.0.0 |
| h11 | 0.16.0 |
| idna | 3.11 |
| numpy | 2.4.4 |
| openpyxl | 3.1.5 |
| outcome | 1.3.0 |
| packaging | 26.0 |
| pandas | 3.0.2 |
| pip | 25.3 |
| pycparser | 3.0 |
| PySocks | 1.7.1 |
| python-dateutil | 2.9.0 |
| six | 1.17.0 |
| sniffio | 1.3.1 |
| sortedcontainers | 2.4.0 |
| soupsieve | 2.8.3 |
| trio | 0.33.0 |
| trio-websocket | 0.12.2 |
| typing_extensions | 4.15.0 |
| tzdata | 2025.3 |
| urllib3 | 2.6.3 |
| websocket-client | 1.9.0 |
| wsproto | 1.3.2 |
| xlrd | 2.0.2 |

## System Tools (Winget)
- Notepad++ 8.9.1
- TeamViewer 15.76.3
- AnyDesk 9.0.10
- RustDesk 1.4.6
- RealVNC Server 7.12.0
- RealVNC Viewer 7.6.0
- ownCloud 5.3.1
- TeraCopy 3.17
- mRemoteNG 1.76.20
- Bitwarden 2026.2.1
- Red Panda C++ 3.4
- Google Chrome
- Microsoft Edge
- Windows Terminal
- Snagit 2021
- Google Drive
- Microsoft OneDrive
- Python 3.13

## Not Installed
- Node.js / npm: NOT INSTALLED
- Cargo / Rust: NOT INSTALLED
- Chocolatey: NOT INSTALLED
- .NET Global Tools: NONE

## Recovery Location
D:\Drive'ım\AntigravityWorkspace\SystemMemory\
- system_snapshot.json
- system_snapshot.txt
- MASTER_RECOVERY_SYSTEM.ps1
- README.md

## Workflow Rule
For every future project, ALWAYS implement **Self-Bootstrapping Auto-Installation**:
1. Do not rely on external `setup_env.ps1` files or manual dependency installation.
2. Embed prerequisite checks at the very beginning of the main application script (e.g., in a wrapper PowerShell script or main Python file).
3. If dependencies (like Python itself, or specific pip packages) are missing, the script must automatically install them (e.g., `winget install -e --id Python.Python.3.13`, `pip install <package>`).
4. After verifying and auto-installing missing prerequisites, automatically launch the main application logic without requiring the user to restart the process.
