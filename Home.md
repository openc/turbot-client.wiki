# Troubleshooting

## `Read-only file system`

Write your files to `Turbotlib.data_dir`. You must `require 'turbotlib'`.

## `Unable to access jarfile`

Turbot will not copy any JAR files from your git repository. The available JAR files are:

PDFBox:

* version 2.0.0-RC1: `/usr/local/lib/pdfbox-app-2.0.0-RC1.jar`
* earlier version: `/usr/local/lib/pdfbox-app.jar`
