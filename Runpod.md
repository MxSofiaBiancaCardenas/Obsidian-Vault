[How Do I Transfer Data Into My Runpod? | Runpod Blog](https://www.runpod.io/blog/transfer-data-into-runpod)[Documentation](https://docs.runpod.io/overview)

create a pod

To ssh runpod (connect you terminal to runpod), copy the generated ssh from your deployed runpod then run it on your terminal

To connect in VSCode [docs](https://docs.runpod.io/pods/configuration/connect-to-ide)

To install rsync in runpod terminal, apt update and apt upgrade first

**REMINDERS**
- ALWAYS STAY IN / directory Ex. `root@1e57e8d9c457:/#`
- no sudo
- does not currently supports 24 (only 22 so it can only install ros2 humble)
- headless (to access gui try ComfyUi?)
- **Docker Compose is not supported:** Runpod runs Docker for you, so you cannot spin up your own Docker instance or use Docker Compose on Pods. If your workflow requires Docker Compose, create a custom template with a pre-built Docker image that contains all necessary components

**Notes**
- Volume Disk is connected to pod; Pod deletion -> volume is also deleted
- use Network Volumes when you want your data to persist even after pod deletion
- if receives a `bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)` run this in runpod terminal

```
apt update
apt install locales -y
locale-gen en_US.UTF-8
update-locale LANG=en_US.UTF-8
```


# Environment

```jsx
python -m venv  --system-site-packages venv
```

```jsx
source ./venv/bin/activate
```

# LOCAL TO RUNPOD

## 1. runpodctl
- [Installation instructions](https://docs.runpod.io/runpodctl/overview#linux)
- quick, easy, preferrably small to medium files
- in terminal
- need to [install](https://docs.runpod.io/runpodctl/overview) runpodctl cli in local first to communicate with it through your local terminal

**To send (run in your LOCAL terminal)**
```
runpodctl send <file/folder> --code <podname>
```

## 2. SCP
- no file size limit
- need ssh configuration first
- replace `43201` and `194.26.196.6` with your Pod’s port and IP

**To send a SINGLE FILE (run in your LOCAL terminal)**
	`scp -P 43201 -i ~/.ssh/id_ed25519 ~/documents/example.txt root@194.26.196.6:/root/example.txt`

**To send a DIRECTORY (run in your LOCAL terminal)**
use `-r` for recursive copying
	`scp -r -P 43201 -i ~/.ssh/id_ed25519 ~/documents/example_dir root@194.26.196.6:/root/example_dir`

## 3. rsync
- good for large datasets and regular backup operations
- has incremental transfers (files that already exist at the destination aren't transferred again)

**Essential flags**
- `a` (archive) - Preserves permissions, timestamps, and attributes (essential for directories)
- `v` (verbose) - Shows detailed transfer information
- `z` (compress) - Compresses data during transfer (saves bandwidth, uses more CPU)
- `p` (progress) - Displays transfer progress
- `d` (delete) - Removes files from destination that don’t exist in source

**To send a SINGLE FILE (run in your LOCAL terminal)**
	`rsync -avz -e "ssh -p 43201" ~/documents/example.txt root@194.26.196.6:/root/example.txt`

**To send a DIRECTORY (run in your LOCAL terminal)**
Transfer directory contents only (note the trailing slash):
	`rsync -avz -e "ssh -p 43201" ~/documents/example_dir/ root@194.26.196.6:/root/example_dir/`

Transfer the directory itself (no trailing slash):
	`rsync -avz -e "ssh -p 43201" ~/documents/example_dir root@194.26.196.6:/root/`

	Ex: `rsync -avzp -e "ssh -p 52231" ~/ocr root@206.41.93.58:/workspace/`


# RUNPOD TO LOCAL
## 1. runpodctl

**To send (runpod terminal)**
```
runpodctl send <file/folder>
```

**To receive (local terminal)**
run the given command and code

```
runpodctl receive <givencode> 
```
Ex:`runpodctl receive 5073-immune-germany-front-14`

## 2. SCP

**To send a SINGLE FILE (run in your LOCAL terminal)**
	`scp -P 43201 -i ~/.ssh/id_ed25519 root@194.26.196.6:/root/example.txt ~/documents/example.txt`

**To send a DIRECTORY (run in your LOCAL terminal)**
use `-r` for recursive copying)
	`scp -r -P 43201 -i ~/.ssh/id_ed25519 root@194.26.196.6:/root/example_dir ~/documents/example_dir`

## 3. rsync

**Downloading a SINGLE FILE (run in your LOCAL terminal)**
`rsync -avz -e "ssh -p 43201" root@194.26.196.6:/root/example.txt ~/documents/example.txt`

Ex: `rsync -avzp -e "ssh -p 52231" root@206.41.93.58:/workspace/rootkey.csv ~/Downloads/rootkey1.csv`

**Downloading a DIRECTORY (run in your LOCAL terminal)**
Transfer directory contents only (note the trailing slash):
`rsync -avz -e "ssh -p 43201" root@194.26.196.6:/root/example_dir/ ~/documents/example_dir/`

Ex: `rsync -avzp -e "ssh -p 52231" root@206.41.93.58:/workspace/ocr/ ~/ocr1/`

Transfer the directory itself (no trailing slash):
`rsync -avz -e "ssh -p 43201" root@194.26.196.6:/root/ ~/documents/example_dir`