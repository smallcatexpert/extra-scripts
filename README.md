# Extra Scripts

A collection of customizable Bash scripts designed to simplify and automate backup tasks for Plex Media Server, general appdata, and specific folders. These scripts are especially useful for Unraid or other home server environments.

## 📦 Included Scripts
[Release Notes](release_notes.md)

- `backup_plex.sh`  
  Backs up Plex Media Server data using a provided configuration file.

- `backup_appdata.sh`  
  Backs up specified application data folders with flexible config support.

- `backup_folder.sh`  
  Generic backup script for any folder you want to protect.

## 🐍 Python Scripts

- `idarr.py`  
  Intelligent metadata enrichment and renaming tool for media poster files. Automatically queries TMDB and renames assets with consistent identifiers (TMDB, TVDB, IMDB) based on detected patterns.

## 🧩 Config Files

- `backup_plex.sample.conf`
  Sample config file for `backup_plex.sh`.

- `backup_appdata.sample.conf`  
  Sample config file for `backup_appdata.sh`.

- `exclude-file.txt`  
  Example list of paths to exclude during backup (used by `tar` when configured in the appdata backup).

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/smallcatexpert/extra-scripts.git
cd extra-scripts
```

### 2. Make the scripts executable

```bash
chmod +x backup_plex.sh backup_appdata.sh backup_folder.sh
```

### 3. Prepare private settings

Copy `backup_plex.sample.conf` to `backup_plex.conf` and `backup_appdata.sample.conf` to `backup_appdata.conf` beside the scripts. Both scripts source shell code from their config files. Use trusted copies, restrict access and keep them out of commits. Add `/backup_appdata.conf` to your local `.git/info/exclude` before entering private values because the tracked ignore file omits it.

The appdata job requires Docker and an existing destination. Install `7z` if using appdata compression. Review paths, retention, compression, exclusions and container stop lists before running. Check that the destination has sufficient space. Use a dedicated backup destination for each job. Folder cleanup can delete older directories under the destination, including unrelated ones.

### 4. Run one configured backup

| Task | Example |
| --- | --- |
| Plex | `./backup_plex.sh` |
| Docker appdata | `./backup_appdata.sh` |
| One folder | `./backup_folder.sh -s /path/to/source -d /path/to/dedicated-backups -k 2` |

Verify the archive and test restoration to a separate location before scheduling a job.

### Poster renaming

Install `requirements.txt` in a Python virtual environment. Review `dot.env` and configure `SOURCE_DIR` and `TMDB_API_KEY` privately in `.env`. Preview with `python idarr.py --dry-run` on a copy of the artwork before allowing renames.

📝 License

This project is licensed under the [MIT License](https://github.com/Drazzilb08/extra-scripts/blob/main/LICENSE).

👤 Author

Created and maintained by [Drazzilb08](https://github.com/Drazzilb08)