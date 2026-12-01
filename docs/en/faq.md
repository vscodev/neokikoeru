# FAQ

## The program fails to start after an update. What should I do?

Neokikoeru occasionally ships breaking updates. If the program does not work properly after updating, run `neokikoeru prune` to clear the application data and start over. Note that you should
**deactivate your license** before doing so.

> [!TIP]
> On Windows, if you are not comfortable with the command line, type `%AppData%` in the File Explorer address bar and press Enter, then delete the `neokikoeru` folder.

## Why is my media library empty?

Neokikoeru is a self-hosted service; the software itself provides no content. You need to import your own media, see [Adding Storages](/en/guide/storages).

## Why does scraping keep reporting a network error?

Your network cannot reach DLsite directly. Set the `HTTP_PROXY` and `HTTPS_PROXY` environment variables to your proxy address.

## Why do some works fail to scrape with `product not found`?

Some DLsite tags, such as `Loli`, are only accessible from Japanese IP addresses. If a work carries those tags, switch your proxy to a Japanese node.

## Can I add a subtitle badge to works in the media library?

No. To stay compatible with third-party cloud storage and to improve performance, Neokikoeru does not recursively fetch everything inside a work folder but loads content on demand, so during scanning the program does not know whether a work contains subtitles.

## Can I add works that are not of the “Voice / ASMR” type?

Yes. The program does not restrict this, and you can add any work sold on DLsite.

## I forgot the administrator password. What should I do?

Run `neokikoeru admin reset-pwd` to reset it.
