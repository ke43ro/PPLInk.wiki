The Advanced options screen currently (v 1.4.0.36) includes two options
1. Export a list of the files recorded in the database, and
2. Import a list from another installation.
Pending releases will add features to edit the list manually or update the list by scanning the disk.

### Export
The export feature creates a tab-delimited text file in the Documents folder containing a line for every record in the table T_FILES. The columns F_name, F_Path, F_altname, Selected and Inactive are included and this file can be compared with that from other installations to check for differences.

### Import
The import feature is intended mainly to ease installation on a new system and will allow the user to transfer the "Selected" state, the "Inactive" state and "Alternative Text".  NB: PPLink does not use the Selected option currently.  It was included in the design to reduce browsing and search time, but experience with the prototype (named Projection Helper - ProHelp) has shown that the search is instantaneous and the complication was not included in the design of PPLink.

There are extensive options available:

**Selected Flag**
* Remove my Selected flags if the matching file in the Import list is not Selected
* Set my Selected flags if the matching file in the Import list is Selected
These two options are independent. If both are unchecked, no changes will be made in the
installation doing the Import

**Inactive Flag**
* Remove my Inactive flags if the matching file in the Import list is not Inactive
* Set my Inactive flags if the matching file in the Import list is Inactive
These two options are independent. If both are unchecked, no changes will be made in the
installation doing the Import. NB: This feature does not check whether the relevant files exist on disk or not. The Table Update feature will synchronise the database state with the file system.
Import will also list files that are missing from either of the installations and it is possible to
save this list as a tab-delimited text file for at leisure analysis.

**Alternative Text**
* Replace my Alternative text with that attached to the matching file in the Import list
* Extend my Alternative text with that attached to the matching file in the Import list
If both of these are unchecked, no changes will be made in the installation doing the Import.
However the two options are mutually exclusive. If you tick one, the system will untick the
other. If you choose Replace, the process will replace all Alternative text where the
matching file’s Alternative text is not blank. If you choose extend, the text from the matching
file will be added to the end of the existing text except where:
1. The incoming text is completely included within the existing text - no change
2. The existing text is completely included within the incoming text - the new text
completely replaces the existing

### Table Edit
The planned table edit feature will allow direct access to the table T_FILES so that a skilled user can adjust the table manually for any reason. Possible objectives will be to alter the Inactive or Selected status of any file or to delete records that are redundant or no longer wanted.

This feature should not be used to add new records to the table.

### Table Update
The planned table update feature will run a scan of the disk to update the table records to match.  Options will be available to:
1. Set new files to Selected if desired
2. Mark records for missing files as Inactive or delete these records