The Advanced Features screen provides access to features that allow the administrator to maintain the database in good order and to synchronise a number of installations. It currently (v 1.4.0.43) includes five options:
1. Export or Import a list of files.
2. Edit the database (File List)
3. Update the File List
4. Compare your File List with the Master (stored on Google Drive)
5. Enable/disable the option to automatically add files to the Short List as you use them

### Export/Import

File List Export/Import opens a screen that gives access to extended options.

**Export**

The export feature creates a tab-delimited text file in the Documents folder containing a line for every record in the table T_FILES. The columns F_name, F_Path, F_altname, Selected and Inactive are included and this file can be compared with that from other installations to check for differences.

**Import**

The import feature is intended mainly to ease installation on a new system and will allow the user to transfer the "Selected" state, the "Inactive" state and "Alternative Text".  It uses the Export file from another installation.

There are extensive options available:

_Selected Flag_
* Remove my Selected flags if the matching file in the Import list is not Selected
* Set my Selected flags if the matching file in the Import list is Selected
These two options are independent. If both are unchecked, no changes will be made in the
installation doing the Import

_Inactive Flag_
* Remove my Inactive flags if the matching file in the Import list is not Inactive
* Set my Inactive flags if the matching file in the Import list is Inactive
These two options are independent. If both are unchecked, no changes will be made in the
installation doing the Import. NB: This feature does not check whether the relevant files exist on disk or not. The Table Update feature will synchronise the database state with the file system.
Import will also list files that are missing from either of the installations and it is possible to
save this list as a tab-delimited text file for at leisure analysis.

_Alternative Text_
* Replace my Alternative text with that attached to the matching file in the Import list
* Extend my Alternative text with that attached to the matching file in the Import list
If both of these are unchecked, no changes will be made in the installation doing the Import.
However the two options are mutually exclusive. If you tick one, the system will untick the
other. If you choose Replace, the process will replace all Alternative text where the
matching file’s Alternative text is not blank. If you choose extend, the text from the matching
file will be added to the end of the existing text except where:
1. The _incoming_ text is completely included within the _existing_ text - no change
2. The _existing_ text is completely included within the _incoming_ text - the new text
completely replaces the existing

### Edit File List
The Edit feature provides a modifiable display of table T_FILES so that a skilled user can adjust the table manually for any reason. Possible objectives will be to add Alternative Text, to alter the Inactive or Selected status of any file or to delete records that are redundant or no longer wanted.

NB: This feature should not be used to add new records to the table.  See Update File List.

### Update File List
The Update feature will remove any duplicate entries in the table.  If the entry removed was included in a Play List, the list entry will be altered to point to the file that it duplicated.  It will then run a scan of the disk to update the table records to match.

Options are available to:
* Set new files to Selected if desired
* Mark records for missing files as Inactive or delete these records
When records are deleted, there are further options to specify how to handle the records in any Play Lists.
* Remove Inactive marks on entries where the matching file is found on the disk if desired

The results of the update are stored in a List Box on the screen and can be copied and pasted into a word processor for analysis at leisure.

### Compare With Master
There is a master copy of the Parklea Music File Collection stored as a Computer Backup on the Google Drive belonging to kiparkleajourney@kairos.org.au.  This drive also holds a Sheet named LyricsMatch that includes a script that will create a listing of all the files stored in the Backup.  Save this sheet as a TSV file and it can be read by the PPLink Compare feature.  Results are stored in a List Box on the screen and can be copied and pasted into a word processor for analysis at leisure.

The MASTERS folder must be specified to match how the database has been set up.  The Compare feature does not read the disk, but it needs to know where the files are kept so that it can match the entries in the Compare file.  The Compare file is the TSV file that was saved from the Cloud Storage.

### Automatically add to Short List
The Short List is a set of records in table T_FILES that have the field selected set to Y.  The Main screen has an option to only show these files which provides a faster selection.  If you turn the option off and use a file that was not previously on the Short List, PPLink will automatically set selected to Y if the automatic option is enabled.

Both options relating to the Short List are saved in Settings when altered so PPLink starts up in the same mode as it was when you last used it.