Configuration file is formatted in the following form:

`keyword` `value`

Supported keywords are:

**sptf** file name of the melcor binary plot file (MELPTF default)

**iStart** plot record number to start with (default = 0, i.e.: start with the first record)

**iStop** plot record to stop with (default = 0, i.e.: go to the end)

**iStep** plot every `iStep`th record (default = 1, i.e.: plot all records)

**sTitle** Text to be shown in the chart title

**spdfdir** folder to put single page pdfs

**spdffn** file name of joined pdf (it is put into pdf subfolder)

**iClean** default value **0**: pdf files in the `spdfdir` from previous run are kept, **1** files in `spdfdir` are all deleted at the start of the script 

**bPrintOpt** check output of configuration options to the console, `True` print options `False` do not