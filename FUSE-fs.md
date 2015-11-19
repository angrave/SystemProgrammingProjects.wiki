Project ideas
* Implement a filesystem with versioning
  * Users should interact with the most recent version of a file
  * Archives of old versions of files should be kept
  * Allow users to diff different versions of files and revert files back to previous versions
* Add logging to a filesystem
  * Log accesses to all files
  * Logs should include name of the user who accessed the file, time of access, and if the file was read or written
  * Try logging illegal accesses; if a user tries to access a file they shouldn't, log it!
* Create a networked filesystem
  * Behaves just as typical filesystem, but files are distributed over a network instead of all being stored locally
  * Hard mode: Cache files locally to improve access times
* Make a filesystem that caches the first page of each file