# Usage Tips

## Subtitle Association

Neokikoeru automatically loads subtitles in `.lrc`, `.vtt`, `.srt` and `.ass` formats. Matching is exact: the subtitle must be
in the same directory as the audio file and must share the same file name.

> [!TIP]
> If your browser supports [Document Picture-in-Picture](https://developer.mozilla.org/en-US/docs/Web/API/Document_Picture-in-Picture_API),
> you can turn on picture-in-picture subtitles to keep them visible even outside the browser.

## File Indexing

Neokikoeru builds an index automatically as you browse a work's files. If the file source changes, click the sync icon shown
below to refresh and rebuild the index.

![reindex-work-files](/images/reindex-work-files.webp)

## File Vault

Encrypt files to protect your privacy; Neokikoeru decrypts them automatically while you browse or play.

### Encrypt

```sh
$ neokikoeru encrypt <pattern...>
```

### Decrypt

```sh
$ neokikoeru decrypt <pattern...>
```

> [!TIP]
> `pattern` is the file or directory to encrypt or decrypt and supports wildcards. For example,
> `neokikoeru encrypt "*.mp4"` encrypts every MP4 file in the current directory.

> [!IMPORTANT]
> Encrypted files end with `.d2dcrypt`. **Never modify the file name in any way**, otherwise Neokikoeru cannot decrypt it
> correctly.

## Deleting Works

Neokikoeru can delete a work together with its source files. The behavior depends on the storage driver:

| Storage Driver | Policy                          |
|----------------|---------------------------------|
| Local storage  | Delete permanently              |
| Cloud drive    | Move to trash where possible    |
| WebDAV         | Depends on the upstream         |

> [!CAUTION]
> With the “Local storage” driver, files are deleted permanently and cannot be recovered. Please be careful!
