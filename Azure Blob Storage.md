- Documentation [Link](https://learn.microsoft.com/en-us/azure/storage/blobs/)
- Guide [Tutorial](https://www.youtube.com/watch?v=ah1XqItWkuc&t=947s)

# Data Transfer Methods
- Storage migration [overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-migration-overview?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json&bc=%2Fazure%2Fstorage%2Fblobs%2Fbreadcrumb%2Ftoc.json)

## AzCopy
- Rapid, one-off, or incremental, small to medium scale data transfer (typically < 1 TB per job) to or from Azure
- [Installation](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-install-linux-package?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json&bc=%2Fazure%2Fstorage%2Fblobs%2Fbreadcrumb%2Ftoc.json&tabs=dnf)
- [Overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-files?toc=%2Fazure%2Fstorage%2Ffiles%2Ftoc.json&tabs=smb-createfileshare%2Csmb-uploadfile%2Csmb-uploaddirectory%2Csmb-uploaddirectorynew%2Csmb-uploaddirectorycontents%2Csmb-uploadspecificfiles%2Csmb-usewildcard%2Csmb-uploaddatetime%2Csmb-downloadfile%2Csmb-downloaddirectory%2Csmb-downloaddirectorycontent%2Csmb-downloadspecificfiles%2Csmb-downloadwildcard%2Csmb-downloaddatetime%2Csmb-downloadsnapshotfile%2Csmb-downloadsnapshotdirectory%2Csmb-copyfiletoaccount%2Csmb-copyfilesnapshottoaccount%2Csmb-copydirectorytoaccount%2Csmb-copydirectorysharesnapshottoaccount%2Csmb-copysharestoaccount%2Csmb-copysharesnapshottoaccount%2Csmb-copyaccounttoaccount%2Csmb-copyaccountsnapshottoaccount%2Csmb-synclocaltoaccount%2Csmb-syncaccounttolocal%2Csmb-syncaccounts%2Csmb-syncdirectory%2Csmb-syncsnapshottoaccount)
- Reference [docs](https://github.com/Azure/azure-storage-azcopy/wiki/azcopy_copy)
- need SAS Token/URL (it's better to allow all permissions)
### Upload
1. Upload a file
```
azcopy copy 'C:\myDirectory\myTextFile.txt' 'https://mystorageaccount.file.core.windows.net/myfileshare/myTextFile.txt?[SAS]' --preserve-permissions=true --preserve-info=true
```
Example
```
azcopy copy '/home/sofia/bag2rlds/rosbag_to_rlds.ipynb' 'https://blobtorunpod.blob.core.windows.net/datatest?sp=rw&st=2026-02-20T02:17:43Z&se=2026-03-31T10:32:43Z&spr=https&sv=2024-11-04&sr=c&sig=ApdGg%2FkeY%2BL9iLc%2BYUUvP8afaPhaM7HyhzYt3M2x2VE%3D'
```

2. Upload a directory
```
azcopy copy 'C:\myDirectory' 'https://mystorageaccount.file.core.windows.net/myfileshare?[SAS]' --recursive --preserve-permissions=true --preserve-info=true
```
Example
```
azcopy copy '/home/sofia/new_app' '<Blob_SAS_URL>' --recursive
```

3. Upload the contents of a directory
	- use --recursive to upload all subdirectories
```
azcopy copy 'C:\myDirectory\*' 'https://mystorageaccount.file.core.windows.net/myfileshare/myFileShareDirectory?[SAS]' --preserve-permissions=true --preserve-info=true
```
Example
```
azcopy copy '/home/sofia/new_app/*' 'azcopy copy '/home/sofia/new_app/*' 'https://blobtorunpod.blob.core.windows.net/datatest/new_app?sp=rw&st=2026-02-20T02:17:43Z&se=2026-03-31T10:32:43Z&spr=https&sv=2024-11-04&sr=c&sig=ApdGg%2FkeY%2BL9iLc%2BYUUvP8afaPhaM7HyhzYt3M2x2VE%3D' --recursive
' --recursive
```

### Download
1. Download a file
```
azcopy copy 'https://mystorageaccount.file.core.windows.net/myfileshare/myTextFile.txt?[SAS]' 'C:\myDirectory\myTextFile.txt' --preserve-permissions=true --preserve-info=true
```
Example
```
azcopy copy 'https://blobtorunpod.blob.core.windows.net/datatest/rosbag_to_rlds.ipynb?sp=rw&st=2026-02-20T02:17:43Z&se=2026-03-31T10:32:43Z&spr=https&sv=2024-11-04&sr=c&sig=ApdGg%2FkeY%2BL9iLc%2BYUUvP8afaPhaM7HyhzYt3M2x2VE%3D' '/home/sofia/Downloads'
```

2. Download a directory
```
azcopy copy 'https://mystorageaccount.file.core.windows.net/myfileshare/myFileShareDirectory?[SAS]' 'C:\myDirectory'  --recursive --preserve-permissions=true --preserve-info=true
```
Example
```
azcopy copy 'https://blobtorunpod.blob.core.windows.net/datatest/new_app?sp=racwdl&st=2026-02-20T03:12:52Z&se=2026-03-31T11:27:52Z&spr=https&sv=2024-11-04&sr=c&sig=EgaH01MpTVwj1ozrM00%2BBUmp7cDvdHYMStyD44kt%2F30%3D' '/home/sofia/Downloads' --recursive
```

3. Download the contents of a directory
```
azcopy copy 'https://mystorageaccount.file.core.windows.net/myfileshare/myFileShareDirectory/*?[SAS]' 'C:\myDirectory' --preserve-permissions=true --preserve-info=true
```
Example
```
azcopy copy 'https://blobtorunpod.blob.core.windows.net/datatest/new_app/*?sp=racwdl&st=2026-02-20T03:12:52Z&se=2026-03-31T11:27:52Z&spr=https&sv=2024-11-04&sr=c&sig=EgaH01MpTVwj1ozrM00%2BBUmp7cDvdHYMStyD44kt%2F30%3D' '/home/sofia/Downloads/new_app' --recursive
```

### Sync
- synchronize local storage with azure blob storage
- reference [docs](https://github.com/Azure/azure-storage-azcopy/wiki/azcopy_sync)

Usage:
  azcopy sync [flags]

Aliases:
  sync, sc, s

1. Sync a single file:

azcopy sync "/path/to/file.txt" "https://[account].blob.core.windows.net/[container]/[path/to/blob]"

Same as above, but also compute an MD5 hash of the file content, and then save that MD5 hash as the blob's Content-MD5 property. 

   - azcopy sync "/path/to/file.txt" "https://[account].blob.core.windows.net/[container]/[path/to/blob]" --put-md5

Sync an entire directory including its subdirectories (note that recursive is by default on):

   - azcopy sync "/path/to/dir" "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]"
or
  - azcopy sync "/path/to/dir" "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" --put-md5

Sync only the files inside of a directory but not subdirectories or the files inside of subdirectories:

   - azcopy sync "/path/to/dir" "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" --recursive=false

Sync a subset of files in a directory (For example: only jpg and pdf files, or if the file name is "exactName"):

   - azcopy sync "/path/to/dir" "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" 
     --include-pattern="*.jpg;*.pdf;exactName"

Sync an entire directory but exclude certain files from the scope (For example: every file that starts with foo or ends with bar):

   - azcopy sync "/path/to/dir" 
     "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" --exclude-pattern="foo*;*bar"

Sync a single blob:

   - azcopy sync "https://[account].blob.core.windows.net/[container]/[path/to/blob]?[SAS]" 
     "https://[account].blob.core.windows.net/[container]/[path/to/blob]"

Sync a virtual directory:

   - azcopy sync "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]?[SAS]" 
     "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" --recursive=true

Sync a virtual directory that has the same name as a blob (add a trailing slash to the path in order to disambiguate):

   - azcopy sync "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]/?[SAS]" 
     "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]/" --recursive=true

Sync an Azure File directory (same syntax as Blob):

   - azcopy sync "https://[account].file.core.windows.net/[share]/[path/to/dir]?[SAS]" 
     "https://[account].file.core.windows.net/[share]/[path/to/dir]" --recursive=true

Note: if include and exclude flags are used together, only files matching the include patterns are used, 
but those matching the exclude patterns are ignored.
