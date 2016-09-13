# KloudDAV

WebDAV wrapper for various Cloud services built on [wsgidav](https://github.com/mar10/wsgidav)


**DON'T FORGET TO UPDATE wsgidav.conf**


## Supported Cloud services
* [Naver Ndrive](https://github.com/hojel/klouddav/wiki/cloud_service#ndrive)
* [Baidu Yun](https://github.com/hojel/klouddav/wiki/cloud_service#bdyun)


## Limitation

* It doesn't redirect request, but data. What it means is that the server reads data from Ndrive and sent it to the app. webdav is developed to provide files in the server.
* Write operation is not supported yet.


## App that supports WebDAV streaming

### Comic

* ComicGlass (_iOS_)
* AirComix (_iOS_/_Android_)
* Challenge Comic Reader (_Android_)
* Comic Reader Mobi (_Android_)

### Music

* nPlayer (_iOS_)
* capriccio (_iOS_)
* FileBrowser (_iOS_)

### Etc
* GoodReader (_iOS_)
* ES File Explorer, Solid File Explorer (_Android_)

## Similar Projects

* [clouddav](https://github.com/mar10/clouddav)
* [comicdav](https://github.com/hojel/comicdav)
