
## Works

Test so far is epub and cbz files, each in a sub directory. Can they be:

  * seen
  * downloaded

dir2opds does NOT support search.

Apps:

  * https://librera.mobi/wiki/faq/working-with-opds-online-catalogs/
  * Alreader - epub fine - can see CBZ but won't download
  * FBreader - epub fine - can see CBZ but won't download (maybe a pro feature?
  * https://play.google.com/store/apps/details?id=com.obreey.reader  - epub fine - can see CBZ but won't download
  * PageTurner - only supports epub
  * https://play.google.com/store/apps/details?id=org.kill.geek.bdviewer only supports CBx, can see it but download/view doesn't work
  * :exclamation: https://play.google.com/store/apps/details?id=com.flyersoft.moonreader can see folders but then claims can not resolve host. Looks like it is expecting fully qualified path

## Errors

TODO log access to server

Assume no detail in the error message unless documented otherwise

  * Perfect Viewer - crashes
  * https://github.com/Utazukin/Ichaival - claims invalid URL
  * https://github.com/sethchhim/Kuboo - looking for a non-OPDS server (seen in access logs `/all?groupByFolder=true` and `/all?groupByFolder=true`)

## Untest

  * https://sugoi.gitbook.io/lanraragi/advanced-usage/external-readers#generic-opds-readers
  * https://komga.org/clients/opds.html

