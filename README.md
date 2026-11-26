<p align="center">
  <img src="assets/banner.png" alt="python-code-snippets — 14 small, standalone Python tools" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-blue.svg" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/tools-14-orange.svg" alt="14 tools">
  <img src="https://img.shields.io/badge/deps-mostly%20stdlib-lightgrey.svg" alt="Mostly standard library">
</p>

<p align="center"><b>English</b> · <a href="README.tr.md">Türkçe</a></p>

# python-code-snippets

**14 small, standalone Python tools I actually use** for file management, media conversion, networking and project setup.

This isn't a framework. Every tool lives in its own folder and runs alone, so you can copy just the one you need. Most of them only use the Python standard library. The ones that need more say so in the table below.

## Quick start

```bash
git clone https://github.com/Mefamex/python-code-snippets.git
cd python-code-snippets/netsweep      # pick any tool folder
python main.py --help
```

## The toolbox

### 📁 Files & directories
| Tool | What it does | Needs |
| --- | --- | --- |
| [directory_explorer](directory_explorer/) | Walks a directory tree, calculates sizes and exports the result as JSON and TXT | stdlib |
| [file_analyzer.py](file_analyzer.py) | Scans a folder recursively and prints a table of file types, counts and sizes | stdlib |
| [web_FileTreeCreator](web_FileTreeCreator/) | Builds a JSON file tree (size, date, full URL) for a website or docs folder | stdlib |
| [web_LinkTreeCreator](web_LinkTreeCreator/) | Scans `.html` files and builds a JSON link tree for site navigation | stdlib |

### 🎞️ Media
| Tool | What it does | Needs |
| --- | --- | --- |
| [convert_to_wav](convert_to_wav/) | Batch-converts every audio file in a folder to 44.1 kHz / 16-bit / mono WAV | `ffmpeg` |
| [image-converter](image-converter/) | Resizes and compresses images to Instagram's size and quality limits (RAW and HEIC too) | `Pillow` |
| [image_metadata_modify](image_metadata_modify/) | Reads, edits and reports EXIF metadata of photos | `Pillow`, `piexif` |
| [m3u8_video_downloader](m3u8_video_downloader/) | Downloads an `.m3u8` stream and saves it as `.mp4` | `ffmpeg`, `requests` |

### 🌐 Network
| Tool | What it does | Needs |
| --- | --- | --- |
| [netsweep](netsweep/) | Keeps finding live hosts on your LAN and scans their ports in parallel. Linux & Windows, JSON/CSV output | stdlib (optional `nmap`) |
| [localHost-server](localHost-server/) | Serves the current folder over HTTP and picks the first free port for you | stdlib |

### 🛠️ Dev & project setup
| Tool | What it does | Needs |
| --- | --- | --- |
| [check_file_dependencies](check_file_dependencies/) | Checks a module's dependencies, installs missing ones and validates versions | `packaging` |
| [pip_update_install_necessary](pip_update_install_necessary/) | Upgrades all pip packages in one go and backs up the installed list | `pip` |
| [python_project_structuring](python_project_structuring/) | Creates a ready-to-use folder layout for a new Python project | stdlib |
| [multiThread](multiThread/) | A small thread-safe thread pool you can import into your own scripts | stdlib |

Most folders have their own README with usage and examples. Those READMEs are in Turkish for now. English versions are on the way, and PRs are welcome.

## Responsible use

- **netsweep** is a port scanner. Only scan networks you own or have permission to test.
- **m3u8_video_downloader** is meant for content you have the right to download.

## Contributing

Found a bug, or have a small tool that fits here? Open an [issue](https://github.com/Mefamex/python-code-snippets/issues) or send a PR. Keep tools standalone, one folder per tool, with a short README.

## License

[MIT](LICENSE) © 2025-2026 [Mefamex](https://github.com/Mefamex)
