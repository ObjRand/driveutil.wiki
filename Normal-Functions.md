# GetDrivesLetterFromName (drive_name)

Gets a drives letter from the name. Args = [drive_name]

# SearchForDriveName (drive_name)

Searches for a drive with the given name. Args = [drive_name]

# GetUsedDrives ()

Get all drives used currently

# GetDrivesSpace (drive_letter, space_number = 1, display_GB_MB_KB = True)

You can access:


   1 - All Space In Usb.  (GB)


   2 - All Space Used In Usb. (GB)


   3 - Space Available. (GB)




Display GB or Not! (EX: 19GB OR 19)


Command used: shutil.disk_space() (import shutil)


Args = [drive_letter, space_number = 1, display_GB_MB_KB = True]