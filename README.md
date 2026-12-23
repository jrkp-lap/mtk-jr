# mtk-jr
<img width="1024" height="1024" alt="Gemini_Generated_Image_cf78c716b7d0b612" src="https://github.com/user-attachments/assets/b73f2c1f-a5ed-47df-a74f-623a049cd036" />

Markdown
# MTK JR

MTK JR is a CLI-only build copied and derived from **MTK Client** (`mtkclient`), modified by **xcan2** for MediaTek exploitation, reading/writing flash, and device operations across desktop (Linux/macOS/Windows) and Android (via Termux). This project is copied from **MTK Client** (100% derived from MTK Client) and modified by **xcan2**.

## Overview

- Copied from **MTK Client** (`mtkclient`) and modified by **xcan2**.
- Terminal-only workflow (no GUI or icon files), supporting offline vendoring via `install_offline_vendor.sh` / `install_offline_vendor.bat` and `mtk_vendor_bootstrap.py`.
- Supports BROM mode, preloader mode, and V6 loader workflows as well as Python module and API integration.

## Installation

Clone or extract the repository and install dependencies (or use offline vendoring):

```bash
git clone <repository-url>
cd mtk-jr-2.1.4.1
pip install -r requirements.txt
For offline / Termux vendoring:

Bash
bash install_offline_vendor.sh
Usage
All module imports, API module fetching code, and execution code are included below. Replace placeholders (<...>) with your actual values before running.

1. Module Imports & Bootstrap
Python
import logging
import os
import sys

import mtk_vendor_bootstrap  # noqa: F401  (loads ./vendor first if present)

from mtkclient.Library.DA.mtk_da_handler import DaHandler
from mtkclient.Library.mtk_class import Mtk
from mtkclient.Library.mtk_main import Main, metamodes
from mtkclient.config.mtk_config import MtkConfig
2. New API Module Fetch Command (fetch_api_module)
Python
import importlib
import urllib.request
from pathlib import Path


def fetch_api_module(
    module_name: str,
    api_url: str | None = None,
    target_dir: str = ".",
    api_key: str | None = None,
):
    """
    New API module fetch helper:
    - If `api_url` is provided, fetches module source code from the API endpoint,
      writes `<module_name>.py` into `target_dir`, and imports it dynamically.
    - Otherwise, imports an existing local/installed module by `module_name`.
    """
    out_dir = Path(target_dir)
    out_dir.mkdir(parents=True, exist_ok=True)

    if api_url:
        headers = {"Accept": "text/plain, application/json"}
        if api_key:
            headers["Authorization"] = f"Bearer {api_key}"

        req = urllib.request.Request(api_url, headers=headers, method="GET")
        with urllib.request.urlopen(req, timeout=30) as resp:
            if resp.status != 200:
                raise RuntimeError(f"API module fetch failed with HTTP {resp.status}")
            payload = resp.read().decode("utf-8")

        module_path = out_dir / f"{module_name}.py"
        module_path.write_text(payload, encoding="utf-8")

        if str(out_dir.resolve()) not in sys.path:
            sys.path.insert(0, str(out_dir.resolve()))

    return importlib.import_module(module_name)
3. Execution Code (CLI & Python API)
CLI Execution
Bash
python mtk.py devices
python mtk.py r boot,vbmeta boot.img,vbmeta.img
python mtk.py w boot boot.patched
python mtk.py reset
Python API Execution
Python
def init_mtk(preloader=None, loader=None, serialport=None, loglevel=logging.INFO):
    config = MtkConfig(loglevel=loglevel, gui=None, guiprogress=None)
    config.loader = loader
    if preloader and os.path.exists(preloader):
        config.preloader_filename = preloader
        with open(config.preloader_filename, "rb") as pf:
            config.preloader = pf.read()
    return Mtk(config=config, loglevel=loglevel, serialportname=serialport)


def connect_da(mtk, directory=".", loglevel=logging.INFO):
    da_handler = DaHandler(mtk, loglevel)
    mtk = da_handler.connect(mtk, directory)
    if mtk is None:
        return None, None
    mtk = da_handler.configure_da(mtk)
    return mtk, da_handler


def run():
    # Example: fetch a new API module dynamically (optional)
    api_mod = fetch_api_module(
        module_name="mtk_custom_api_ext",
        api_url=os.environ.get("MTK_API_MODULE_URL"),
        target_dir=".",
        api_key=os.environ.get("MTK_API_KEY"),
    )
    if hasattr(api_mod, "register"):
        api_mod.register()

    mtk = init_mtk(preloader=None, loader=None)
    mtk, da_handler = connect_da(mtk=mtk, directory=".")
    if mtk and da_handler:
        data = da_handler.da_rs(
            start=0,
            sectors=0x4000,
            filename="",
            parttype="user",
            display=False,
        )
        print(data.hex())


if __name__ == "__main__":
    run()
Credits
Copied From: MTK Client (mtkclient) by Bjoern Kerler (B.Kerler) and contributors — this project is copied from MTK Client.

Modified By: xcan2 — modifications and extensions to jrkp-lap / MTK JR.

Exploit & Ecosystem Credits: kamakiri [xyzz], linecode exploit [chimera], hakujoudai exploit [chimera] ([R0rt1z2], [Shomy]), Chaosmaster, Geert-Jan Kreileman, and all upstream contributors.

License
Licensed under the GPLv3, consistent with the upstream MTK Client project.
