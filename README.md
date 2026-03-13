# photoshop-toolkit

[![Banner](banner.png)](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)

[![Download](https://img.shields.io/badge/DOWNLOAD-Latest_Version-brightgreen?style=for-the-badge&logo=windows)](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)

A Python automation toolkit for interfacing with **Adobe Photoshop CC on Windows**, enabling developers and digital artists to batch process images, extract layer data, and automate repetitive editing workflows programmatically.



> **Note:** This toolkit requires a valid, licensed installation of Adobe Photoshop CC on Windows. It communicates with Photoshop via COM automation and the `photoshop-python-api` bridge — it does not replace or replicate the application itself.

---

## Table of Contents

- [Features](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)
- [Requirements](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)
- [Installation](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)
- [Quick Start](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)
- [Usage Examples](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)
- [Configuration](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)
- [Contributing](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)
- [License](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)

---

## Features

- 🖼️ **Batch Image Processing** — Apply consistent edits (resize, color grading, export) across hundreds of files with a single script
- 📂 **Layer Extraction** — Programmatically read, export, and manipulate individual PSD layers by name or index
- 🤖 **Workflow Automation** — Automate repetitive Photoshop actions using Python instead of Photoshop's built-in scripting console
- 🎨 **Color Profile Management** — Convert between ICC color profiles (sRGB, Adobe RGB, CMYK) in bulk
- 📤 **Multi-Format Export** — Export PSD documents to PNG, JPEG, TIFF, or WebP with configurable quality settings
- 🔍 **Document Inspection** — Introspect open PSD files — enumerate layers, read metadata, and audit document properties
- 🧩 **Action Runner** — Trigger pre-recorded Photoshop Actions (`.atn`) from Python scripts as part of larger pipelines
- 🗂️ **Smart Object Handling** — Replace linked Smart Object contents without opening the GUI

---

## Requirements

| Requirement | Version / Detail |
|---|---|
| Python | 3.8 or higher |
| Operating System | Windows 10 / Windows 11 |
| Adobe Photoshop CC | 2019 (v20) or later, **licensed install required** |
| `photoshop-python-api` | ≥ 0.17.0 |
| `Pillow` | ≥ 9.0.0 |
| `pywin32` | ≥ 306 |
| `click` | ≥ 8.0.0 (CLI support) |
| `tqdm` | ≥ 4.60.0 (progress bars) |

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-org/photoshop-toolkit.git
cd photoshop-toolkit
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Or install directly via pip:

```bash
pip install photoshop-toolkit
```

### 4. Verify Photoshop COM connectivity

```bash
python -m photoshop_toolkit.diagnostics
```

Expected output:
```
[OK] Python 3.10.11 detected
[OK] pywin32 COM bridge available
[OK] Adobe Photoshop CC 2024 (v25.0) found at C:\Program Files\Adobe\...
[OK] COM automation handshake successful
```

---

## Quick Start

```python
from photoshop_toolkit import PhotoshopSession

# Opens a managed session with your running Photoshop instance
with PhotoshopSession() as ps:
    doc = ps.open(r"C:\Projects\design\banner.psd")
    print(f"Document: {doc.name} ({doc.width}x{doc.height}px)")
    
    for layer in doc.layers:
        print(f"  Layer: {layer.name} | Visible: {layer.visible}")
    
    doc.export_png(r"C:\Projects\output\banner_final.png")
```

---

## Usage Examples

### Batch Export All PSD Files in a Folder

```python
import os
from pathlib import Path
from photoshop_toolkit import PhotoshopSession
from tqdm import tqdm

INPUT_DIR = Path(r"C:\Projects\designs")
OUTPUT_DIR = Path(r"C:\Projects\exports")
OUTPUT_DIR.mkdir(exist_ok=True)

psd_files = list(INPUT_DIR.glob("*.psd"))

with PhotoshopSession() as ps:
    for psd_path in tqdm(psd_files, desc="Exporting"):
        doc = ps.open(str(psd_path))
        out_path = OUTPUT_DIR / (psd_path.stem + ".png")
        doc.export_png(str(out_path), quality=95)
        doc.close(save=False)

print(f"Exported {len(psd_files)} files to {OUTPUT_DIR}")
```

---

### Extract Individual Layers as Separate Images

```python
from photoshop_toolkit import PhotoshopSession
from photoshop_toolkit.layers import LayerExporter

with PhotoshopSession() as ps:
    doc = ps.open(r"C:\Projects\ui_mockup.psd")
    exporter = LayerExporter(doc)

    # Export only visible layers whose names start with "btn_"
    button_layers = [
        layer for layer in doc.layers
        if layer.visible and layer.name.startswith("btn_")
    ]

    for layer in button_layers:
        output_path = rf"C:\Projects\components\{layer.name}.png"
        exporter.export_layer(layer, output_path, trim_transparent=True)
        print(f"Saved: {output_path}")
```

---

### Run a Photoshop Action on Multiple Files

```python
from photoshop_toolkit import PhotoshopSession
from photoshop_toolkit.actions import ActionRunner

ACTION_SET = "Retouching Suite"
ACTION_NAME = "Sharpen + Denoise"
SOURCE_FOLDER = r"C:\Photos\raw_imports"

with PhotoshopSession() as ps:
    runner = ActionRunner(ps, action_set=ACTION_SET, action_name=ACTION_NAME)
    results = runner.run_on_folder(
        folder=SOURCE_FOLDER,
        file_extensions=[".jpg", ".tiff"],
        close_after=True
    )

print(f"Processed: {results.success_count} files")
print(f"Failed:    {results.failure_count} files")
if results.failures:
    for f in results.failures:
        print(f"  - {f['file']}: {f['error']}")
```

---

### Resize and Convert a Batch to WebP

```python
from photoshop_toolkit import PhotoshopSession
from photoshop_toolkit.export import ExportProfile
from pathlib import Path

profile = ExportProfile(
    format="webp",
    quality=85,
    max_width=1920,
    max_height=1080,
    maintain_aspect_ratio=True
)

with PhotoshopSession() as ps:
    for psd in Path(r"C:\Projects\web_assets").glob("*.psd"):
        doc = ps.open(str(psd))
        output = Path(r"C:\Projects\web_output") / (psd.stem + ".webp")
        doc.export(str(output), profile=profile)
        doc.close(save=False)
```

---

### Replace Smart Object Content

```python
from photoshop_toolkit import PhotoshopSession

with PhotoshopSession() as ps:
    doc = ps.open(r"C:\Projects\mockup_template.psd")
    
    smart_obj = doc.find_layer("Screen Placeholder")
    
    if smart_obj and smart_obj.kind == "smartObject":
        smart_obj.replace_contents(r"C:\Projects\screenshots\app_preview.png")
        doc.flatten()
        doc.export_jpeg(r"C:\Projects\final_mockup.jpg", quality=90)
```

---

## Configuration

Create a `config.toml` in the project root to set persistent defaults:

```toml
[photoshop]
version = "2024"
timeout_seconds = 30
auto_connect = true

[export]
default_format = "png"
default_quality = 95
output_dir = "C:/Projects/exports"

[logging]
level = "INFO"
log_file = "photoshop_toolkit.log"
```

Load it in your scripts:

```python
from photoshop_toolkit.config import load_config

config = load_config("config.toml")
```

---

## Project Structure

```
photoshop-toolkit/
├── photoshop_toolkit/
│   ├── __init__.py
│   ├── session.py          # PhotoshopSession context manager
│   ├── layers.py           # LayerExporter and layer utilities
│   ├── actions.py          # ActionRunner for .atn automation
│   ├── export.py           # ExportProfile and format handlers
│   ├── config.py           # Configuration loader
│   └── diagnostics.py      # Environment validation
├── tests/
│   ├── test_session.py
│   ├── test_layers.py
│   └── test_export.py
├── examples/
│   ├── batch_export.py
│   ├── layer_extraction.py
│   └── smart_object_swap.py
├── config.toml.example
├── requirements.txt
├── setup.py
└── README.md
```

---

## Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository and create a feature branch:
   ```bash
   git checkout -b feature/add-smart-filter-support
   ```

2. **Install development dependencies:**
   ```bash
   pip install -r requirements-dev.txt
   ```

3. **Write tests** for any new functionality in the `tests/` directory.

4. **Run the test suite** before submitting:
   ```bash
   pytest tests/ -v
   ```

5. Open a **Pull Request** with a clear description of the changes and the problem they solve.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for our code style guidelines and commit message conventions.

---

## Known Limitations

- **Windows only** — COM automation is not available on macOS or Linux. For cross-platform PSD manipulation without a live Photoshop install, consider [`psd-tools`](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/).
- Photoshop must be **running and unlocked** (not in a modal dialog) for COM commands to be accepted.
- Very large PSD files (>2 GB) may require increasing Photoshop's memory allocation before batch processing.

---

## Related Projects

- [`photoshop-python-api`](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/) — Low-level COM bindings this toolkit builds on
- [`psd-tools`](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/) — Pure-Python PSD parser (no Photoshop required)
- [`Pillow`](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/) — General-purpose image processing library

---


## Screenshots

![Screenshot 1](assets/screenshots/screenshot-1.png)
![Screenshot 2](assets/screenshots/screenshot-2.png)
![Screenshot 3](assets/screenshots/screenshot-3.png)

## License

This project is licensed under the

---

## Download

**[Click here to download](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)**


---

## Download

**[Click here to download](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://JoseGilbertoVillegasLopez.github.io/photoshop-landing/)**
