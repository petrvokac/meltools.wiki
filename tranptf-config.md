
<p>Configuration file format example:<br \>
<br \>
&INPUT<br \> 
stitle = "new title"<br \>
smelptfi = "MELPTF1", "MELPTF2" <br \>
smelptfo = "melptftr"<br \>
inrpd = 10 <br \>
sstarttime = ""<br \>
sendtime = ""<br \>
svarlist="varlist.txt"<br \>
/<br \>
<br \>
</p>

<p>
It is in FORTRAN namelist format. Namelist name is "&INPUT" and the
 file should end by "/". Input variables are:

<ul>
  <li><b>stitle</b> : title written into the new plot file
  (character*110) <br />
  Default value: title from the input file</li>

  <li><b>smelptfi</b> : input files, up to <b>20</b> input files can
  be specified, comma separated strings (array of character*20) <br />
  Default value: empty string, at least one valid input file is
  obligatory.
  </li>

  <li><b>smelptfo</b> : output file name (just one!) (character*20)
   <br /> Valid file name should be profided.  <br /> If the file
   exists, it is not overwritten but the transformation stops.
  </li>

 <li><b>sstarttime</b> : start time from the input file <i>i</i> to
  output (array of character*20)  <br />
  Default value: empty string, i.e.: no limit</li>

  <li><b>sendtime</b> : end time from the input file <i>i</i> to output
  (array of character*20)  <br />
  Default value: empty string, i.e.: no limit</li>

  <li><b>ievery</b> : output only every <code>ivery</code>-th record from the
  <i>i</i> input file (array fo integer) <br />
  Default value: 1
  </li>
 
  <li><b>inrpd</b> : number of records per dot in stdout (integer)
  <br /> Default value: 1<br /> One dot will be written to stdout
  per <i>inrpd</i> records written to the output.  Value
  of <i>inrpd</i> is ignored when <i>ievery</i>&gt;1.
  Symbol <code>x</code> is written to stdout for every record read
  from the input but not written to the output (when conditions given
  by <i>sstarttime</i>, <i>sendtime</i> and <i>ievery</i> are not met.
  </li>
 
  <li><b>svarlist</b> : filename (character*20) <br /> this file
      should contain list of variables to output <br /> format: one
      variable name per line <br /> Default value: empty string, i.e.:
      no filtering.  <br /> <font color="red">Note</font>: the last
      variable in the <i>svarlist</i> should be scalar. When it is a
      vector variable, the transformation is stopped.
  </li>

  <li><font color="red"><b>sdtmin</b> skip records with time-timelast&lt;dtmin</font><br />
  (array of character*20)  <br />
  Default value: empty string, i.e.: all records will be read</li>
  
</ul>  

<p>
Input values for arrays can be specified as comma separated list or
per item, i.e.: previous example can written in the following
way:<br \>
<br \>
&INPUT<br \> 
stitle = "new title"<br \>
smelptfi(1) = "MELPTF1" <br \>
smelptfi(2) = "MELPTF2" <br \>
... <br \>
/<br \>
<br \>
</p>
