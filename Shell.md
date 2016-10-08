

## TAR 

Extract single file

`tar -x ./filename/to/extract -f tarfile.tar`

## DU - DISK USAGE

To show all directories size including sub directories, type

`du -h`

To calculate the current directory size you are in (-s stand for summary)

`du -sh`

To show all the 1 level sub directories size (which you are not interested at sub sub directories.)

`du -sh *`

To show the size of specific directory

`du -sh /home`

To show the size of all sub directories of a specific directory

`du -sh /home/*`

Find large files

`find /wwwroot -type f -size +200000k -exec ls -lh {} \;`