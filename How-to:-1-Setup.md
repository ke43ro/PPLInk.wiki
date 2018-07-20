
### New Installations

New installations of PPLink require that MS SQL Express be installed.  If it is not already, it will be automatically downloaded for you.  Advanced users who already have a different SQL database manager installed might be able to forestall the installation.  You will then need to know the connection string for your database for entry during setup.

You need to have the PowerPoint files installed in folders as described in Concept before installing PPLink since a step in Set Up scans the files to build the database.

PPLink is available as a ZIP file containing an MS ClickOnce installation package.  It is recommended that this be expanded into a folder named PPLink in the Windows DownLoads folder - see the section Updates for more information.  Double click on setup.exe to install.

The installation process automatically starts the program and a warning will be given that it needs some setup.

Then the Main screen shows.  Press Set Up to continue.

The default SQL Server should be OK if you have not previously installed a SQL server on the same machine.  Press Test on Step 1.  If it fails, you will have to try other settings.  Click on the Step 1 instructions for some additional advice.

Once the checkbox gets ticked, click on Test for Step 2.  If the specific database (ProHelp) is not found, it will be created.

Once the Step 2 checkbox is ticked, use the Step 3 button Browse for MASTERS folder to find the PowerPoint files collection MASTERS folder.  Then Press Test.

Use the Load table button to scan the disk and enter records into the database.  Close this dialog and the Step 3 checkbox will be ticked.  At this point, the installation is complete and PPLink is ready to run.  It will close first to allow the database installation to synchronise properly.

If you have an Export file from another installation, you can run that now to set your Short List.  See Advanced section.

### Updates

PPLink is available as a ZIP file containing an MS ClickOnce installation package.  This format requires that updates be installed from the same location as the original.  To bypass this requirement, the program must be uninstalled and reinstalled as new.  The database will not be affected, but completely uninstalling this type of application can be extremely difficult.

If your installation followed the recommendation, just extract the files from the most recent ZIP into the folder named PPLink in the Windows DownLoads folder and run setup.exe from there.

If the new version requires upgrades to the database, these will be done during startup and then PPLink will close to force synchronisation.  If you have skipped some versions, this might happen several times.  Once the Main screen appears, PPLink should be ready to run.