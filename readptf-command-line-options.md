Command line arguments:

1. (string) plot file name

2. (string) variable name(s) - varindex - list - time - sp - index - check

3. (integer) option:

                     0 - time not in output,

                     1 - time in the first column (default),

                     2 - time max min imax imin

                     3 - like 2 but min>0.0

                     4 - time sum

                     5 - variable index in the MELPTF data array

only for varindex:

(integers) indexes of the variable in the MELPTF data array (limited by 10000 integers in the current version) 
for varindex the third command line argument (option) is obligatory with possible values: 0,1,2,3,4
Output according to second command line argument:

variable: (TIME) value (value ... )

for option 5 output looks like:

Key : number of times the key was found in the plot file (if it is 1 index value can be used safely) 
list of indexes for variable 
* (indicates end of output)

varindex: (TIME) value (value ... )

list: list of variables :

variable number

variable name

the first index of the variable in the MELPTF data array
unit

time: TIME DT CPU CYCLE

sp: 72 characters following .SP/ keyword in the binary output

index: list of variables :

variable name (on one line)

variable MELCOR indexes (i.e.: number of CVH control volume, number of flow path ...) 
(up to 10 numbers per line)
*
check: some information about MELPTF

Notes:

variable name can be followed by dot and MELCOR (volume) index
with dot but without the volume index, the whole array is output examples:

CVH-MASS.1 : total cvh mass in volume 1

CVH-MASS.1. : cvh pool mass for all cvh volumes

CVH-MASS.1.1 : cvh pool mass in volume 1

Several variable names can be specified at the same time, separated by character # .

Examples:

To get three column data set: TIME CVH-P.101 CVH-TVAP.101 you can use: 

readptf.exe MELPTF CVH-P.101#CVH-TVAP.101 

or 

readptf.exe MELPTF "CVH-P.101 CVH-TVAP.101"

Using command: 
readptf.exe MELPTF CVH-P.#CVH-TVAP. 

you will get data set containing pressure and gas temperature for all the cvh volumes.
The lenght of the second command line argument is limited to 10000 characters. If this limit is exceeded, variables specified at the end will be ignored. Check the presence of the last variable using option 5.
variable name which includes brackets () should be protected in quotes to avoid expansion in shell
to find out index(es) of the variable in the MELPTF data array you can: 
look into the output of "list" and find out the starting index of the variable in the array 
look into the output of "index" and find out position of the node (control volume) in the array of the variable 
and add these two numbers to get index in the MELPTF data array 

or 

you can use e.g.:

readptf.exe MELPTF CVH-P.␣5 

Note that the value of the variable index in the MELPTF data array may change after MELCOR restart.
