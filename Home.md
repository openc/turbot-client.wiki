# Troubleshooting

## `Read-only file system`

Write your files to `Turbotlib.data_dir`. You must `require 'turbotlib'`.

## `Unable to access jarfile`

Turbot will not copy any JAR files from your git repository. The available JAR files are:

PDFBox:

* version 2.0.0-RC1: `/usr/local/lib/pdfbox-app-2.0.0-RC1.jar`
* earlier version: `/usr/local/lib/pdfbox-app.jar`

## Exceptions

>/usr/local/rvm/gems/ruby-1.9.3-p545/gems/turbot-runner-0.2.7/lib/turbot_runner.rb:25:in `get_and_validate_schema_path': TurbotRunner::InvalidDataType (TurbotRunner::InvalidDataType)

Check the `data_type` property in your `manifest.json` at the top-level and in any `transformers`. It should be set and equal to an existing schema in [this directory](https://github.com/openc/openc-schema/tree/master/schemas) within [openc-schema](https://github.com/openc/openc-schema).

> invalid multibyte char (US-ASCII) (SyntaxError)

Turbot is running Ruby 1.9.3, not Ruby 2, so you need a `# coding: utf-8` magic comment as the first line of your files.

> cannot load such file -- <filepath> (LoadError)

All code files must be explicitly listed in your `manifest.json` under `files`.

> /usr/local/rvm/rubies/ruby-1.9.3-p545/lib/ruby/1.9.1/net/ftp.rb:298:in `getresp': 451 Requested action aborted: Remote IP address can not be changed from control to data session (Net::FTPTempError)

You must set the FTP client to passive mode, e.g. `ftp.passive = true` where `ftp` is an instance of `Net::FTP`.

> /usr/local/rvm/rubies/ruby-1.9.3-p545/lib/ruby/site_ruby/1.9.1/rubygems/package/tar_reader.rb:42:in `initialize': closed stream (IOError)
> /usr/local/rvm/rubies/ruby-1.9.3-p545/lib/ruby/1.9.1/net/ftp.rb:459:in `read': Interrupt

These, and really any other mysterious exceptions, are due to Turbot killing the process as soon as it identifies an invalid record.
