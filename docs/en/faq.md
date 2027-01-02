# FAQ

## The program fails to start after an update. What should I do?

Neokikoeru occasionally ships breaking updates. If the program does not work properly after updating, go to the **System maintenance** section of the Dashboard and click **Clear application data**. Choose **Remove configuration only** or **Clear all application data** as needed, then confirm and follow the setup wizard to reinitialize. Note that you should
**deactivate your license** before doing so.

> [!NOTE]
> **Clear application data** is only available while the service is stopped. If the service is running, click **Stop service** first.

## Why is my media library empty?

Neokikoeru is a self-hosted service; the software itself provides no content. You need to import your own media, see [Adding Storages](/en/guide/storages).

## Why does scraping keep reporting a network error?

Your network cannot reach DLsite directly. Configure a proxy in the `proxy` section of the configuration file, see [Proxy Configuration](/en/config/proxy).

## Why do some works fail to scrape with `product not found`?

Some DLsite tags, such as `Loli`, are only accessible from Japanese IP addresses. If a work carries those tags, switch your proxy to a Japanese node.

## Can I add a subtitle badge to works in the media library?

No. To stay compatible with third-party cloud storage and to improve performance, Neokikoeru does not recursively fetch everything inside a work folder but loads content on demand, so during scanning the program does not know whether a work contains subtitles.

## Can I add works that are not of the “Voice / ASMR” type?

Yes. The program does not restrict this, and you can add any work sold on DLsite.

## I forgot the administrator password. What should I do?

In the **System maintenance** section of the Dashboard, click **Reset administrator password**. After confirmation, a new random password is generated and the old password stops working immediately; sign in with the new password.
