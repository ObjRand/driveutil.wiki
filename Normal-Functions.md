# GetDrivesLetterFromName (drive_name)

Gets a drives letter from the name. Args = [drive_name]

# SearchForDriveName (drive_name)

Searches for a drive with the given name. Args = [drive_name]

# GetUsedDrives ()

Get all drives used currently

# GetDrivesSpace (drive_letter, space_number = 1, display_GB_MB_KB = True)

You can access:\n
   1 - All Space In Usb.  (GB)\n
   2 - All Space Used In Usb. (GB)\n
   3 - Space Available. (GB)\n
   \n
Display GB or Not! (EX: 19GB OR 19)\n
Command used: shutil.disk_space() (import shutil)\n
Args = [drive_letter, space_number = 1, display_GB_MB_KB = True]