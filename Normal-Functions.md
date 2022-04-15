# GetDrivesLetterFromName (drive_name)

Gets a drives letter from the name. Args = [drive_name]

# SearchForDriveName (drive_name)

Searches for a drive with the given name. Args = [drive_name]

# GetUsedDrives ()

Get all drives used currently

# GetDrivesInfo (drive_letter, info_number = 1)


You can access:


   1 - Volume Name (EX: KINGSTON)


   2 - Volume Serial Number (EX: 0x43097c6b)


   3 - Max Component Length (EX: 255)


   4 - File System Name (EX: FAT32)


And more!
    


Test what you can get! (1 - 22 I think.) (EX: 5 - Is ReadWrite)
    


Command used: \"fsutil fsinfo volumeinfo\" (EX: fsutil fsinfo volumeinfo h:/)


Args = [drive_letter, space_number = 1, display_GB_MB_KB = True]

# GetDrivesSpace (drive_letter, info_number = 1)

You can access:


   1 - All Space In Usb.  (GB)


   2 - All Space Used In Usb. (GB)


   3 - Space Available. (GB)




Display GB or Not! (EX: 19GB OR 19)


Command used: shutil.disk_space() (import shutil)


Args = [drive_letter, space_number = 1, display_GB_MB_KB = True]