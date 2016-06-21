# Introduction

Run time flags allow the user to change the default behavior of the application by passing specific commands to the program prior to it actually running.

## -add <start>-<finish>

This command tells the program to add partial dos files ranging from start to finish. A new file will be generated called AddedPartialDos(<start>-<end>) within the doscar-files directory.

Ex.

`./CDOSVASP -add 0-23`

The code above tells CDOSVASP to add files 0->23 (24 files in total) and CDOSVASP will generate a file called AddedPartialDos(0-23)