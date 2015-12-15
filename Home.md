# Troubleshooting

## `Read-only file system`

Write your files to `Turbotlib.data_dir`. You must `require 'turbotlib'`.

## `Unable to access jarfile`

Turbot will not copy any `jar` files from your git repository. If you are using PDFBox, version 2.0.0-RC1 is at `/usr/local/lib/pdfbox-app-2.0.0-RC1.jar` and an earlier version is at `/usr/local/lib/pdfbox-app.jar`.
