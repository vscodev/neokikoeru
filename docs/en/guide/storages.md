# Adding Storages

Organize your voice works into folders, one folder per work, and **the folder name must contain the work ID**, for example:

```
D:\VOICES
├─RJ395908
└─[みやぢ屋][RJ334212]ガチ恋不可避の耳リフレ2~ぼくっこ店員ゆずるの出張サービス~
```

![add-storage](/images/add-storage.webp)

After the storage is added, click the **Scan** button and choose the folder path you want to scan. Neokikoeru then scrapes
works and adds them to the media library in the background; you can follow the progress on the **Tasks** page.

![scan-storage](/images/scan-storage.webp)

> [!NOTE]
> Duplicate works are overwritten, and the order is not guaranteed.

## Common Options

### Maximum Scan Depth

When a work folder is recognized, the program stops scanning the current directory early; otherwise it keeps descending into
subdirectories until the traversal goes beyond the value set in **Maximum Scan Depth**.

### Ignore Folders

If you want to skip certain directories while scanning, set **Ignore Folders**, which supports wildcards. For example, `_*`
ignores folders whose names start with an underscore `_`, including their subdirectories.

### Force Proxy

When the storage driver is a cloud drive and the upstream supports it, Neokikoeru accesses file resources by redirecting by
default, without consuming server bandwidth. Some cloud drives, however, may not support cross-origin access or may return an
incorrect MIME type, which prevents the browser from displaying or playing the files. In that case, enable **Force Proxy** to
relay the content through the server.

## Local Storage

### Root Folder Path

The absolute path of the target folder, such as `/root`.

## Baidu Netdisk

### Root Folder Path

An absolute path beginning with `/`; the root directory is `/`.

## OneDrive

### Root Folder Path

An absolute path beginning with `/`; the root directory is `/`.

## Google Drive

### Root Folder ID

The unique identifier of the folder, which you can obtain from the browser address bar.

For the target folder URL `https://drive.google.com/drive/folders/1Qd9RC5Lr0J7VHUssBSv5sKDhxnla_GSs`, the trailing string
`1Qd9RC5Lr0J7VHUssBSv5sKDhxnla_GSs` is the folder ID, and the root directory is `root`.

## Aliyun Drive

### Root Folder ID

The unique identifier of the folder, which you can obtain from the browser address bar.

Taking the backup drive as an example, for the target folder URL
`https://www.alipan.com/drive/file/all/backup/623fbf465be853af1a0f44eb8842bdf76d477da9`, the trailing string
`623fbf465be853af1a0f44eb8842bdf76d477da9` is the folder ID, and the root directory is `root`.

## 115 Disk

### Root Folder ID

The unique identifier of the folder, which you can obtain from the browser address bar.

For the target folder URL `https://115.com/?cid=3105489445714151206&offset=0&tab=&mode=wangpan`, the value of the `cid` query
parameter, `3105489445714151206`, is the folder ID, and the root directory is `0`.

## Dropbox

### Root Folder Path

An absolute path beginning with `/`; the root directory is `/`.

## WebDAV

### Server Address

If you want to add a specific folder rather than the root directory, append the corresponding path to the server address. For
example, if the upstream WebDAV server address is `https://dav.jianguoyun.com/dav/` and the target folder is `/Voices/DLsite`,
fill in `https://dav.jianguoyun.com/dav/Voices/DLsite` as the server address.

## Kikoeru

You can sync works from your Kikoeru favorites to Neokikoeru for playback, and they remain available even if the upstream API
server goes down.

> [!NOTE]
> Experimental feature. The Kikoeru server must be compatible with the ASMR.ONE edition, and only works that are not fully
> delisted on DLsite can be imported.

### API Endpoint

The backend API entry point, for example `https://api.asmr.one`.
