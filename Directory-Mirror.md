## Overview

Directory Mirror is designed to create & maintain a mirror of a directory & its subdirectories.

![MainWindow](https://github.com/russellnbrown/directorymirror/blob/master/Screenshots/mainwindow.png)

It will copy new/missing files to the mirror, but has a number of options to choose when to copy an existing file.

* File is newer  
* Optional two minute buffer can be applied to allow for network or file system timing inconsistencies
* File newer but contents must have changed 
* Limit content check to final 100k of file file.
* File newer but size must also have changed.
* File newer but size must also be bigger.
* File fits a filter setting.

![FilterWindow](https://github.com/russellnbrown/directorymirror/blob/master/Screenshots/filterwindow.png)

* File in an include list ( if list is set ).
* File not in an exclude list.
* Directory not in an exclude list.

There is a 'Dry Run' setting to see which files would be copied.



