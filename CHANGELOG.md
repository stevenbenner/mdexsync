# Releases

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
