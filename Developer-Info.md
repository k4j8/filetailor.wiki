# Developer Info
## Directory Structure

The `core` directory is for all commands that get directly called by `__main__.py`. These scripts can modify files on the host system.

The `helpers` directory is for commands that get called by others and do not modify any files on the host system directly.

The `data` directory is for non-Python files.

## Print Syntax

- Use periods.
- No exclamation points.
- File names and device/file IDs go in double quotes.
- Only show success print when a file was changed, so not completing a script.

## Program Flow Charts

### Program Flow: Overview

The chart below shows which files are called by other files.

![overview](overview.png)

### Program Flow: File Imports

The chart below shows how `config.ini` and `filetailor.ini` are imported.

![file_imports](file_imports.png)

### Program Flow: Sync

The chart below shows how the functions within `sync.py` interact between themselves and function in helper files.

![sync](sync.png)

## Updating this Wiki Page

Install `markdown-mermaid-to-images` with pip and convert the Markdown files in `docs/wiki`. While in project root:
```
$ pip install markdown-mermaid-to-images
$ mkdir markdown-images
$ markdown_mermaid_to_images --folder docs/wiki/ --output markdown-images/
```

Then, move the images to `filetailor.wiki` and rename them to the corresponding name. Last, delete the `markdown-images` directory including the remaining Markdown files.
