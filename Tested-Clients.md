
## Works

Test so far is epub and cbz files, each in a sub directory. Can they be:

  * seen
  * downloaded

dir2opds does NOT support search.

NOTE for Microsoft Windows see https://github.com/dubyte/dir2opds/issues/7

Apps:

  * https://librera.mobi/wiki/faq/working-with-opds-online-catalogs/
  * Alreader - epub fine - no comic support, can see CBZ but won't download
  * FBreader - epub fine - CBZ download expects specific mime type
  * PocketBook reader https://play.google.com/store/apps/details?id=com.obreey.reader  - epub fine - can see CBZ but won't download, opened support case unclear if this will change
  * PageTurner - only supports epub
  * Challenger Comics Viewer  https://play.google.com/store/apps/details?id=org.kill.geek.bdviewer only supports CBx, can see it but download/view doesn't work properly, it knows how many pages there are but view is corrupted - NOTE this maybe due to the test black and white images used in test comic (Elf Receiver Radio-Craft August 1936.cbz from https://www.contrapositivediary.com/?p=1197)?
  * https://play.google.com/store/apps/details?id=com.flyersoft.moonreader expects href with with fully qualified URL (protocol, host, port, path)

## Errors

TODO log access to server - use new `-debug` flag to see all access

Assume no detail in the error message unless documented otherwise

  * Perfect Viewer - crashes
  * https://github.com/Utazukin/Ichaival - claims invalid URL, does not appear to even attempt to open
  * https://github.com/sethchhim/Kuboo - looking for a non-OPDS server (seen in access logs `/all?groupByFolder=true` and `/all?groupByFolder=true`)

## Untested

Wikipedia listed clients

  * https://sugoi.gitbook.io/lanraragi/advanced-usage/external-readers#generic-opds-readers
  * https://komga.org/clients/opds.html

