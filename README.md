# GRIP - Glove Rejection and Inspection System

GRIP is a research prototype that detects gloves on a conveyor, identifies individual glove passages, and classifies each accepted glove as **LEFT** or **RIGHT**. It includes a standalone Python Factory Live GUI, a local browser workstation, and an optional native Windows desktop application.

**Status:** Prototype / research system, not an industrial safety-certified controller. Use recorded videos and **SHADOW** mode before any attended hardware testing.

## Quick start on Windows

Install **Git** and **Python 3.10+ (64-bit)**, then open **PowerShell** in VS Code:

```powershell
git clone https://github.com/Abdul-Rahman-bme/Glove-Rejection-Inspection-System.git
cd Glove-Rejection-Inspection-System\current_pipeline
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -e ".[all]"
```

For NVIDIA GPU use, install a compatible **CUDA-enabled PyTorch** build from the [PyTorch installation guide](https://pytorch.org/get-started/locally/) and verify:

```powershell
.\.venv\Scripts\python.exe -c "import torch; print('CUDA available:', torch.cuda.is_available())"
```

### 1. Get the two trained models

The **selected current models** are not stored in Git. After an authorized checkpoint release has been published, download them from [Releases](https://github.com/Abdul-Rahman-bme/Glove-Rejection-Inspection-System/releases) or obtain the approved checkpoints from the project maintainers.

Place them at these exact paths relative to `current_pipeline/`:

```text
checkpoints/production/layer1_glove_seg.pt    # YOLO26s segmentation
checkpoints/production/layer2_chirality.pt    # DINOv3 ConvNeXt-Tiny chirality
```

If the release includes `SHA256SUMS.txt`, verify the model hashes. Once the model assets have been uploaded to a tagged Release, this helper can download and verify them:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\download_grip_models.ps1
```

**Until those assets are released, the downloader will return a download error.** A source-code checkout alone cannot perform trained-model inference.

### 2. Start the latest Factory Live V6 Python GUI

From `current_pipeline/`:

```powershell
$env:PYTHONPATH = (Resolve-Path .\src).Path
& .\.venv\Scripts\python.exe .\tools\Final\factory_live_v6_media_foundation.py
```

In the GUI, choose `configs/factory_v6.yaml`, the two checkpoints above, and a **recorded video** to test first. Confirm camera/ROI settings, model selection and LEFT/RIGHT results. Keep serial and actuation disconnected for initial tests.

### 3. Start the browser workstation (website)

From `current_pipeline/`:

```powershell
& .\.venv\Scripts\python.exe -m glove_chirality.web_app --no-browser
```

Open **http://127.0.0.1:8765** on the computer running the program. This is a **local website**, not a permanently hosted public site. The browser provides Factory Live, extraction, training, inference, model comparison and diagnostics.

The legacy Tk desktop interface is also available:

```powershell
& .\.venv\Scripts\python.exe -m glove_chirality.gui
```

### 4. VS Code port forwarding

If the program runs on a **remote machine opened through VS Code Remote-SSH / a tunnel**:

1. Start the browser workstation on the remote machine.
2. In VS Code, open **View > Terminal > Ports** (or search **Ports: Focus on Ports View** in the Command Palette).
3. Select **Forward a Port**, enter `8765` and keep visibility **Private**.
4. Open the forwarded address in your own browser. If a Host/Origin validation error occurs, do **not** disable the workstation's security checks; access it on the host using `http://127.0.0.1:8765` instead.

For **read-only viewing** by a second device on a trusted private LAN, use:

```powershell
& .\.venv\Scripts\python.exe -m glove_chirality.web_app --lan --no-browser
```

This starts a separate read-only viewer (usually port `8766`) with its own viewer URL/QR and access token. If a VS Code tunnel can reach the viewer, forward only its read-only port for remote observers, keep visibility **Private**, and preserve the viewer token. Do **not** publicly forward the controller port `8765`, expose actuator controls, or set a forwarded port to Public. Port forwarding is not required when running VS Code locally on the same Windows PC.

### 5. Optional native Qt workstation

The native C++/Qt GUI is a separate program and needs a Windows build. See [Native desktop build](current_pipeline/docs/NATIVE_DESKTOP.md). It is **not** installed automatically by the Python commands above.

## Project structure

- [`current_pipeline/`](current_pipeline/) - latest shared source, GUIs, configurations and tests
- [`current_pipeline/docs/FACTORY_V6_QUICKSTART.md`](current_pipeline/docs/FACTORY_V6_QUICKSTART.md) - expanded V6 setup/troubleshooting
- [`current_pipeline/docs/TODAY_WORKSTATION.md`](current_pipeline/docs/TODAY_WORKSTATION.md) - factory testing workflow
- [`Camera_Mount_setup/`](Camera_Mount_setup/) - camera enclosure work
- [`results/`](results/) - historical experiments and selected evidence
- [`Documentation/`](Documentation/) - project documentation

## Technical summary

Camera/video -> single-class glove segmentation -> temporal passage tracking and one crop per accepted passage -> LEFT/RIGHT classifier -> event result. Empty frames, partial gloves and simultaneous gloves require explicit handling. Automated software tests do not establish factory accuracy or rejector safety.

## Usage, data and license notes

This repository is public. Do not upload factory footage, private training data, industrial credentials, or model checkpoints without authorization. Source-code and pretrained-weight licenses are distinct: check Ultralytics and DINOv3 terms, and any applicable collaboration/technology-transfer agreements, before redistributing or deploying models. Physical actuation requires attended validation and a working emergency stop.
