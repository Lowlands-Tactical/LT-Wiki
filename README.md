# Lowlands Tactical Kennisbank

## Lokaal draaien

Met Python geïnstalleerd, voer deze commando's uit in PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\zensical.exe serve
```

Open daarna http://localhost:8000. Om alleen de statische site te bouwen:

```powershell
.\.venv\Scripts\zensical.exe build
```
