---
name: nuvem-cobaia
description: Use when installing, operating, developing, or troubleshooting luisalves23/nuvem-cobaia, a self-hosted photo/video cloud and .cobaia lossless compression project.
---

# Nuvem Cobaia

Source: https://github.com/luisalves23/nuvem-cobaia

## Purpose

Guide users setting up the Nuvem Cobaia photo/video server, managing uploads and backups, using its `.cobaia` compressor, or developing the Python application.

## Requirements and installation

- Supported installer targets: Debian 13 or Ubuntu 24.04+, 64-bit x86_64 or ARM64, at least 2 GB RAM (4 GB tested), and network connectivity for setup.
- The installer requires root and installs system packages, a Python virtual environment, a systemd service, and CLI tools. Explain these system-wide changes before recommending it.
- Install following the project instructions:

```bash
sudo apt install -y git
git clone https://github.com/luisalves23/nuvem-cobaia.git
cd nuvem-cobaia
sudo ./instalar.sh
```

- The service defaults to port 8064 and stores user data in `/var/lib/nuvem-cobaia`. The installer reports the LAN URL and QR code.
- Update with `sudo ./atualizar.sh`; uninstall with `sudo ./desinstalar.sh`.
- Uninstall preserves data by default. `--apagar-dados` is destructive and should only be used after the user explicitly confirms they want their stored files and accounts erased.

## Usage

- Open the displayed address on a phone on the same Wi-Fi and create an account on first use.
- CLI examples:

```bash
nuvem-cobaia importar /media/pendrive/fotos --usuario luis
nuvem-cobaia exportar /media/pendrive/backup --usuario luis
nuvem-cobaia endereco
nuvem-cobaia senha luis
cobaia testar ~/Imagens
cobaia compactar foto.jpg
cobaia extrair foto.jpg.cobaia
```

- Default faithful mode preserves the original bytes. Maximum mode uses lossy AVIF/H.265; warn that it does not retain the original.
- For remote access, recommend a private VPN such as Tailscale or a properly secured HTTPS tunnel; do not advise exposing the unauthenticated service directly to the public internet.

## Development

```bash
pip install -r requirements.txt
NUVEM_DADOS=./dados uvicorn servidor.app:app --port 8064
```

Project areas: `cobaia/` compression format and CLI, `servidor/` FastAPI service, `web/` frontend, `docs/` documentation, and `testes/` tests.
