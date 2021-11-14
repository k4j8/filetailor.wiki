# Developer Info
## Folder Structure

The `core` folder is for all commands that get directly called by `__main__.py`. These scripts can modify files on the host system.

The `helpers` folder is for commands that get called by others and do not modify any files on the host system directly.

The `data` folder is for non-Python files.

## Print Syntax

- Use periods.
- No exclamation points.
- File names and device/file IDs go in double quotes.
- Only show success print when a file was changed, so not completing a script.

## Program Flow Charts

### Program Flow: Overview

The chart below shows which files are called by other files.

```mermaid
graph
subgraph filetailor
  main.py
end
subgraph core
  clean.py
  initialize.py
  sync.py
  update_yaml.py
end

main.py --> config.py

main.py --> load_config.py
main.py --> load_yaml.py

main.py --> initialize.py
main.py --> clean.py
main.py --> update_yaml.py
main.py --> sync.py

get_option.py --> config.py
load_config.py --> config.py
okay_to_continue.py --> get_option.py

clean.py --> config.py
clean.py --> okay_to_continue.py
initialize.py --> load_config.py
initialize.py --> config.py
initialize.py --> okay_to_continue.py
sync.py --> okay_to_continue.py
sync.py --> get_option.py
sync.py --> config.py
sync.py --> diff.py
update_yaml.py --> okay_to_continue.py
update_yaml.py --> config.py
```

### Program Flow: File Imports

The chart below shows how `config.ini` and `filetailor.ini` are imported.

```mermaid
graph

linkStyle default interpolate basis

subgraph __main__.py
main1[Load config.ini]
main2[What function are you running?]
main3[No additional checks]
main4[Record path]
main5[ERROR]
main6[Do sync/YAML/staging/filetailor.yaml exist?]
main7[ERROR]
main8[Load YAML]
end

subgraph read_filetailor_ini
read1[Does filetailor.ini include expected paths?]
read2[ERROR]
end

subgraph init.py
init1[main]
init2[Record path]
init3[Create filetailor.ini]
init4[Create paths and filetailor.yaml]
end

subgraph find_filetailor_ini
find1[Does filetailor.ini exist?]
end

main1 --> main2
main2 -- None --> main3
main2 -- init --> init1

main2 -- Other --> find1
init1 --> find1
find1 -- No --> main5
find1 -- No --> init3
find1 -- Yes, return path --> main4
find1 -- Yes, return path --> init2

main4 --> read1
init2 --> read1
read1 -- No --> read2
read1 -- Yes --> main6
read1 -- Yes --> init4

main6 -- No --> main7
main6 -- Yes --> main8
```

### Program Flow: Sync
The chart below shows how the functions within `sync.py` interact between themselves and function in helper files.

```mermaid
graph
linkStyle default interpolate basis

subgraph tailor_line
main
update_comments
end

%% Specify order of certain files to avoid overlapping arrows
1((Start))
tailor_file
filter_subfiles
copy_file

1 --> status
1 --> backup
1 --> restore

backup --> backup_or_restore
restore --> backup_or_restore

status --> setup
backup_or_restore --> setup

status --> get_file_status
backup_or_restore --> get_file_status

get_file_status -- dirs --> diff_dir

diff_dir -- dirs --> filter_subfiles

get_file_status -- files --> tailor_file
diff_dir -- dirs --> tailor_file

backup_or_restore -- dirs --> copy_subfiles

backup_or_restore -- files --> copy_files
copy_subfiles -- dirs --> copy_files

copy_files -- both --> create_dir
copy_subfiles -- dirs --> create_dir

copy_files -- both --> copy_file

tailor_file --> main
main --> update_comments
```
