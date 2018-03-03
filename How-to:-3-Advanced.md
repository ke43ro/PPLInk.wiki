The Advanced options screen currently only includes the ability to export a list of the files recorded in the database.  Pending releases will add features to import a list from another installation, to edit the list manually or update the list by scanning the disk.

### Export
The export feature creates a tab-delimited text file in the Documents folder containing a line for every record in the table T_FILES. The columns F_name, F_Path, F_altname, Selected and Inactive are included and this file can be compared with that from other installations to check for differences.

### Import
The planned import feature is intended mainly to ease installation on a new system and will allow the user to transfer the "Selected" state.  NB: PPLink does not use the Selected option currently.  It was included in the design to reduce browsing and search time, but experience with the prototype (named Projection Helper - ProHelp) has shown that the search is instantaneous and the complication was not included in the design of PPLink.

Import will also allow the transfer of Inactive although this column is mainly intended for marking of records where the disk file has disappeared.

Import will also list files that are missing from either of the installations and it will be possible to save this list as a tab-delimited text file.

### Table Edit
The planned table edit feature will allow direct access to the table T_FILES so that a skilled user can adjust the table manually for any reason. Possible objectives will be to alter the Inactive or Selected status of any file or to delete records that are redundant or no longer wanted.

This feature should not be used to add new records to the table.

### Table Update
The planned table update feature will run a scan of the disk to update the table records to match.  Options will be available to:
1. Set new files to Selected if desired
2. Mark records for missing files as Inactive or delete these records