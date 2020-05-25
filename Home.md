Apps tested with dir2opds (mostly Android).

Also see https://github.com/clach04/dir2opds/wiki/Tested-Clients

| reader | epub | cbz | cbr | OPDS-epub | OPDS-cbz | OPDS-cbr | Notes |
| ------- | ---- | --- | --- | ----------- | ----------- | ----------- | ----- |
| [Alreader](https://play.google.com/store/apps/details?id=com.neverland.alreader) | :heavy_check_mark: | :x: | :x: | :heavy_check_mark: |    :x:       |   :x:        | No comic support |
| [Challenger Comics Viewer (CCV)](https://play.google.com/store/apps/details?id=org.kill.geek.bdviewer)  | :x: | :heavy_check_mark: | :heavy_check_mark: | :x: |    :exclamation:       |   :question:        | only supports CBx, can see it but download/view doesn't work properly, it knows how many pages there are but view is corrupted - NOTE this maybe due to the test black and white images used in test comic (Elf Receiver Radio-Craft August 1936.cbz from https://www.contrapositivediary.com/?p=1197)? |
| [FBreader](https://fbreader.org/) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |    :heavy_check_mark: | :heavy_check_mark: | [FBreader](https://fbreader.org/) | CBZ download expects specific mime type |
| [koreader](https://github.com/koreader/koreader/wiki) | :heavy_check_mark: | :heavy_check_mark: | :question: | :heavy_check_mark: |    :heavy_check_mark:       |   :question:         | [CBZ download expects specific mime type. ](https://github.com/clach04/dir2opds/commit/cd51cd37030f336bf6053e56b02cc17921e78b01) Works on e-ink K3 models |
| [Librera](https://librera.mobi/wiki/faq/working-with-opds-online-catalogs/) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: | :heavy_check_mark: | Everything works| 
| [Moon+ Reader](https://play.google.com/store/apps/details?id=com.flyersoft.moonreader) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| expects correctly URL escaped full path | 
| [PageTurner](http://www.pageturner-reader.org/) | :heavy_check_mark: | :x: | :x: | :heavy_check_mark: |    :x:       |   :x:         | No comic support |
| [Perfect Viewer](https://play.google.com/store/apps/details?id=com.rookiestudio.perfectviewer) | :x: | :heavy_check_mark: | :heavy_check_mark: | :x: |    :exclamation:       |   :question:         | can see CBZ but crashes. Crash report submitted |
| [PocketBook reader](https://play.google.com/store/apps/details?id=com.obreey.reader) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |    :exclamation:       |   :question:         | can see CBZ but won't download, opened support case unclear if this will change |


|         |      |     |     |             |             |             |              |

Also see https://github.com/clach04/dir2opds/wiki/Tested-Clients