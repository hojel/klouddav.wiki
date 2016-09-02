# ndrivedav

WebDAV wrapper for [Naver Ndrive](http://ndrive.naver.com) built on [wsgidav](https://github.com/mar10/wsgidav)


**DON'T FORGET TO UPDATE wsgidav.conf**

## Limitation

* It doesn't redirect request, but data. What it means is that the server reads data from Ndrive and sent it to the app. webdav is developed to provide files in the server.
* Write operation is not supported yet.


## App that supports WebDAV streaming

### Comic

* ComicGlass (_iOS_)
* Challenge Comic Reader (_Android_)
* AirComix (_iOS_/_Android_)

### Music

* nPlayer (_iOS_)
* capriccio (_iOS_)
* FileBrowser (_iOS_)
* ES File Explorer, Solid File Explorer (_Android_)

## Similar Projects

* [NdriveFUSE](https://github.com/seokbeomKim/NdriveFUSE)
* [clouddav](https://github.com/mar10/clouddav)
* [comicdav](https://github.com/hojel/comicdav)
