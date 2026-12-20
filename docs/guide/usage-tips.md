# 使用技巧

## 字幕关联

Neokikoeru 支持自动加载 `.lrc` 、`.vtt` 、`.srt` 、`.ass` 格式的字幕，匹配模式为精确匹配，字幕需要和音频在同一目录下，且文件名必须保持一致。

> [!TIP]
> 如果你的浏览器支持[文档画中画](https://developer.mozilla.org/zh-CN/docs/Web/API/Document_Picture-in-Picture_API)
，你可以开启画中画字幕以实现在浏览器外部也能无缝查看。

## 文件索引

Neokikoeru 会在你浏览作品文件时自动建立索引，如果文件源有变动，你可以点击如下图所示的同步图标刷新并重建索引。

![reindex-work-files](/images/reindex-work-files.webp)

## 文件保险箱

对文件加密以保护你的隐私，Neokikoeru 会在你阅览/播放时自动解密。

### 加密

```sh
$ neokikoeru encrypt <pattern...>
```

### 解密

```sh
$ neokikoeru decrypt <pattern...>
```

> [!TIP]
> `pattern` 为要加解密的文件/目录，支持通配符，比如 `neokikoeru encrypt "*.mp4"` 表示加密当前目录下的所有 MP4 文件。

> [!IMPORTANT]
> 加密文件的文件名会以 `.d2dcrypt` 结尾， **切勿对文件名做任何修改** ，否则 Neokikoeru 将无法正确解密。

## 删除作品

Neokikoeru 支持删除作品的同时删除源文件，相关策略如下：

| 存储驱动 | 策略           |
|----------|----------------|
| 本地存储 | 直接删除       |
| 网盘     | 优先移到回收站 |
| WebDAV   | 取决于上游实现 |

> [!CAUTION]
> 当存储驱动为「本地存储」时，文件会被彻底删除，无法恢复，请小心操作！
