# Releases

## mdexsync 1.2

_2026-12-20_

A maintenance release with an update to handle an API change, a couple new checks to handle invalid
chapter releases, and a file permissions security enhancement.

### Release notes

 - **Fix "null" title when title language code is ja-ro.**  
   Due to a change in the MangaDex API, the chapter title lookup was failing and naming chapters
   "null". The program has been updated to correctly fetch title names again.
 - **Ignore chapters that do not include any pages.**  
   Prevent errors caused by chapters that have been published without any page content. This change
   is primarily to handle a case where an official publisher's account has been mislabeled as
   `official: false`. But it has been implemented as a generic check to handle any case where a
   release is published without pages.
 - **Ignore chapters with non-numeric chapter numbers.**  
   It is possible for uploaders to specify non-numeric chapter numbers. This includes things like
   "1a", "1.1a", and "1.1.1" - which this program does not currently support. To avoid potential
   errors or malformed folder names, mdexsync now skips any such chapter numbers and shows a warning
   to let you know.
 - **Improve index cache file/folder permissions.**  
   Change the default permissions of the mdexsync data folder to 0700 and the index file to 0640.

### Change log

Full list of changes in this version:
https://github.com/stevenbenner/mdexsync/compare/v1.1...v1.2


## mdexsync 1.1

_2025-06-30_

A release featuring a download performance increase, a small security enhancement, and various small
improvements to code and documentation.

### Release notes

 - **Refactor page downloading to use a single `curl` call.**  
   This change yields a noticeable performance improvement when downloading chapter pages, makes
   automatic retries more robust, and removes the requirement to have `bc` installed.
 - **Add `--` end of options parameter to commands interacting with API content.**  
   Provides a minor safety and security improvement. It prevents strings received from the server
   from being interpreted as parameters on a command.
 - **Add `-V` option to show program version information.**  
   Any program that lives long enough to have multiple versions should probably have a way for the
   user to easily check what version they're running.
 - **Relocate persistent title cache file to XDG data directory in backwards-compatible manner.**  
   Changed the location from the "cache" directory to the "data" directory to better align with the
   [XDG Base Directory specification][xdgspec]. If you used version 1.0, then the file will
   automatically be moved when you first run version 1.1 or later.
 - **Document that the `-m` option is unlimited by default.**  
   Clarified the description of the option to help users understand that it should be omitted unless
   they intend to limit the download.

[xdgspec]: https://specifications.freedesktop.org/basedir-spec/latest/

### Change log

Full list of changes in this version:
https://github.com/stevenbenner/mdexsync/compare/v1.0...v1.1


## mdexsync 1.0

_2025-03-29_

Initial release.
