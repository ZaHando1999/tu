# tu. · Drittanbieter und Lizenzen

[English](#english) · [Projektlizenz](LICENSE) · [README](README.md) · v2.1.4

Die [Projektlizenz](LICENSE) gilt für die eigenen Bestandteile von tu. Für die unten genannten Komponenten gelten die Rechte und Bedingungen ihrer jeweiligen Urheber. In den gemeinsamen Tabellen findest du Links zu den Projekten und den verwendeten Versionen.

**Im Download enthalten.** Die App liefert 17 Schriften mit. Die unveränderten Lizenztexte einschließlich der Urheberangaben stehen im App-Paket unter `static/fonts/` und sind [unten verlinkt](#fonts).

**Bei der Einrichtung.** Welche Pakete installiert werden, hängt von Betriebssystem, Prozessor und Grafikkarte ab. Die [Paketübersicht](#packages) nennt die direkten Python-Abhängigkeiten aus `pyproject.toml` und die in `uv.lock` erfassten Versionen des veröffentlichten ZIPs. Mehrere Versionen in einer Zeile stehen für verschiedene Zielsysteme. Weitere Abhängigkeiten findest du in der Lockdatei. Prüfe für die konkrete Installation auch die mitgelieferten Lizenztexte der Pakete und ihrer nativen Bibliotheken.

**Medien und Modelle.** Die Anwendung verwendet PyAV. Binärpakete von PyAV und OpenCV können FFmpeg-Bibliotheken enthalten. Das tu.-ZIP liefert kein separates FFmpeg-Programm mit. Für die geladenen Sprachmodelle gelten die Bedingungen der jeweiligen Modellversion. Optionale NVIDIA-Bibliotheken haben eigene Nutzungsbedingungen.

<a id="english"></a>
## Third-party notices

[Project licence](LICENSE) · [README in English](README.md#english) · v2.1.4

The project licence applies to tu.’s own work. Third-party components retain the rights and conditions granted by their authors. The shared tables below link to projects and versions.

**In the download.** The app includes 17 fonts. Their original licence texts and copyright notices are included under `static/fonts/` in the package and linked in the [font table](#fonts).

**During setup.** The installed packages depend on your operating system, CPU and GPU. The [package table](#packages) covers direct Python dependencies from `pyproject.toml` and versions recorded in the released ZIP’s `uv.lock`. Multiple versions reflect different targets. The lockfile lists transitive dependencies. Check the notices shipped with your installed packages and native libraries for their exact terms.

**Media and models.** The app uses PyAV. PyAV and OpenCV wheels may include FFmpeg libraries. The tu. ZIP ships no standalone FFmpeg executable. Downloaded speech models are subject to their own version-specific terms. Optional NVIDIA libraries have separate conditions.

<a id="packages"></a>
## Python-Pakete · Python packages

| Paket / Package | PyPI | Lizenz / Licence |
|---|---|---|
| anthropic | [1.17.0](https://pypi.org/project/anthropic/1.17.0/) | MIT |
| av | [19.1.0](https://pypi.org/project/av/19.1.0/) | BSD-3-Clause |
| cryptography | [48.0.1](https://pypi.org/project/cryptography/48.0.1/), [51.0.1](https://pypi.org/project/cryptography/51.0.1/) | Apache-2.0 OR BSD-3-Clause |
| fastapi | [0.168.0](https://pypi.org/project/fastapi/0.168.0/) | MIT |
| faster-whisper | [1.2.1](https://pypi.org/project/faster-whisper/1.2.1/) | MIT |
| keyring | [25.7.0](https://pypi.org/project/keyring/25.7.0/) | MIT |
| mcp | [1.30.0](https://pypi.org/project/mcp/1.30.0/) | MIT |
| mlx-whisper | [0.4.3](https://pypi.org/project/mlx-whisper/0.4.3/) | MIT |
| numpy | [2.5.5](https://pypi.org/project/numpy/2.5.5/) | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| nvidia-cublas-cu12 | [12.9.2.10](https://pypi.org/project/nvidia-cublas-cu12/12.9.2.10/), [12.9.3.13](https://pypi.org/project/nvidia-cublas-cu12/12.9.3.13/) | NVIDIA cuBLAS |
| nvidia-cudnn-cu12 | [9.29.0.40](https://pypi.org/project/nvidia-cudnn-cu12/9.29.0.40/) | NVIDIA cuDNN |
| onnxruntime | [1.23.2](https://pypi.org/project/onnxruntime/1.23.2/), [1.32.0](https://pypi.org/project/onnxruntime/1.32.0/) | MIT |
| opencv-python-headless | [4.11.0.86](https://pypi.org/project/opencv-python-headless/4.11.0.86/), [5.1.0.95](https://pypi.org/project/opencv-python-headless/5.1.0.95/) | Apache-2.0 |
| pillow | [13.0.0](https://pypi.org/project/pillow/13.0.0/) | MIT-CMU |
| playwright | [1.66.0](https://pypi.org/project/playwright/1.66.0/) | Apache-2.0 |
| pyotp | [2.12.5](https://pypi.org/project/pyotp/2.12.5/) | MIT |
| pypdf | [7.3.1](https://pypi.org/project/pypdf/7.3.1/) | BSD-3-Clause |
| pystray | [0.19.5](https://pypi.org/project/pystray/0.19.5/) | LGPLv3 |
| pywebview | [6.2.1](https://pypi.org/project/pywebview/6.2.1/) | BSD-3-Clause |
| requests | [2.34.2](https://pypi.org/project/requests/2.34.2/) | Apache-2.0 |
| uvicorn | [0.56.0](https://pypi.org/project/uvicorn/0.56.0/) | BSD-3-Clause |

## Werkzeuge und Dienste · Tools and services

- [Python](https://docs.python.org/3/license.html) · [uv](https://github.com/astral-sh/uv) · [Inno Setup](https://jrsoftware.org/isinfo.php)
- [Playwright browsers](https://playwright.dev/python/docs/browsers) · [Chromium](https://www.chromium.org/chromium-projects/) · [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)
- [FFmpeg](https://ffmpeg.org/legal.html) · [PyAV](https://pypi.org/project/av/19.1.0/) · [OpenCV wheels](https://pypi.org/project/opencv-python-headless/)
- [NVIDIA cuBLAS / CUDA](https://docs.nvidia.com/cuda/eula/) · [NVIDIA cuDNN](https://docs.nvidia.com/deeplearning/cudnn/)
- [Supabase](https://supabase.com/terms) · [GitHub](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) · [Datenschutzhinweise / Privacy notice](PRIVACY.md)

<a id="fonts"></a>
## Schriften · Fonts

[SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/) · [Google Fonts](https://github.com/google/fonts)

| Schrift / Font | Lizenztext / Licence |
|---|---|
| Almendra | [OFL-Almendra.txt](docs/fonts/OFL-Almendra.txt) |
| Audiowide | [OFL-Audiowide.txt](docs/fonts/OFL-Audiowide.txt) |
| Bangers | [OFL-Bangers.txt](docs/fonts/OFL-Bangers.txt) |
| Berkshire Swash | [OFL-BerkshireSwash.txt](docs/fonts/OFL-BerkshireSwash.txt) |
| Bubblegum Sans | [OFL-BubblegumSans.txt](docs/fonts/OFL-BubblegumSans.txt) |
| Cabin Sketch | [OFL-CabinSketch.txt](docs/fonts/OFL-CabinSketch.txt) |
| Courgette | [OFL-Courgette.txt](docs/fonts/OFL-Courgette.txt) |
| Creepster | [OFL-Creepster.txt](docs/fonts/OFL-Creepster.txt) |
| Emilys Candy | [OFL-EmilysCandy.txt](docs/fonts/OFL-EmilysCandy.txt) |
| Graduate | [OFL-Graduate.txt](docs/fonts/OFL-Graduate.txt) |
| Kaushan Script | [OFL-KaushanScript.txt](docs/fonts/OFL-KaushanScript.txt) |
| Lemonada | [OFL-Lemonada.txt](docs/fonts/OFL-Lemonada.txt) |
| Limelight | [OFL-Limelight.txt](docs/fonts/OFL-Limelight.txt) |
| Lobster | [OFL-Lobster.txt](docs/fonts/OFL-Lobster.txt) |
| Manrope | [OFL.txt](docs/fonts/OFL.txt) |
| Press Start 2P | [OFL-PressStart2P.txt](docs/fonts/OFL-PressStart2P.txt) |
| Ranchers | [OFL-Ranchers.txt](docs/fonts/OFL-Ranchers.txt) |
