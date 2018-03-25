
<p>
For more details please consult the source code
<code>melendfmod/endf.py</code> function <code>fReadConf</code>.
</p>

<p>
<b>Scalar inputs</b>
</p>

<ul>
  
<li><code>massucore</code> <i>float</i> mass of U in the core
[kg]</li>

<li><code>massuorad</code> <i>float</i> mass of U in the irradiated
sample [kg]</li>

<li><code>outinc</code> <i>string</i> filename for the output of the
MELGEN input include file with DCH data. Default
<code>decay.inc</code>.<br />
For MELCOR 1.8.6 just one file is produced. For MELCOR 2.x two files
named: dch-<code>outinc</code> and tf-<code>outinc</code> containing
pieces of input for DCH and TF packages are produced. 
</li>

<li><code>xmelver</code> <i>float</i> MELCOR version. Default 1.86. If
     it is greater than 2.0, MELCOR2 input format is produced.</li>

</ul>
   
<ul>
<li><code>outpow</code> <i>string</i> filename for the output of power of
MELCOR groups in colums. Default <code>power.txt</code>.</li>

<li><code>outact</code> <i>string</i> filename for the output of
activities in columns.  Default <code>activity.txt</code>. List of
isotopes should be specified in <code>outisot</code>. </li>

<li><code>outgam</code> <i>string</i> filename for the output of
gamma lines.  If ommited no output.</li>

<li><code>outpowtot</code> <i>string1</i> [<i>string2</i>].
<i>string1</i> is filename for the output of total power in columns
(time vs. power). <i>string2</i> is unit of time, default is
<code>s</code> (seconds). If <code>outpowtot</code> is ommited no
output of total power is produced. </li>

<li><code>outactinp</code> <i>string</i> filename for the output of
activities of selected isotopes into origen like output, in
Bq.</li>

<li><code>outactcsv</code> <i>string</i> filename for the output of
activities of selected isotopes into <code>CSV</code> file print
compatible with <a href = "https://www.nucleonica.com"
>Nucleonica</a>, in Bq. List of isotopes should be specified in
<code>outisot</code>.</li>

</ul>

<p>
<b>Composite inputs</b>
</p>

<p><code>begin mass</code><br />
<i>string</i> <i>float</i> <br />
... <br />
<code>end</code><br />
File name of element masses in the irradiated sample and fraction of
this sample in the core.<br />

Format of files with element masses in the irradiated sample is
<i>string</i> <i>float</i> (element name and its mass in <b>g</b>).
</p>

<p>-</p>

<p><code>begin activity</code><br />
<i>string</i> <i>float</i> <i>float</i> [<i>string</i>]<br />
... <br />
<code>end</code><br />
File name of isotope activities in the irradiated sample, fraction of
this sample in the core and time of decay of this sample, time of
decay before mixing (in seconds) and unit of activity (it can be
<code>Bq</code> or <code>Ci</code>, default is <code>Ci</code>). <br />

Format of files with isotope activity in the irradiated sample is
<i>string</i> <i>float</i> (isotope name and activity in appropriate
units). </p>

<p>-</p>

<p><code>begin time</code><br />
<i>float</i> <i>float</i> ...<br />
... <br />
<code>end</code><br />
Time points to calculate decay heat table in seconds. It is checked
whether this sequence of floats is increasing.
</p>

<p>-</p>

<p><code>begin outisot</code><br />
<i>string</i> <i>string</i> ...<br />
... <br />
<code>end</code><br />
List of isotopes to be included into the auxiliary isotope activity
output <code>outact</code> or <code>outactcsv</code>.
</p>

<p>-</p>

<p><code>begin outinv</code><br />
<code>soutinvacti</code> <i>string</i><br />
<code>soutinvmass</code> <i>string</i><br />
<code>bOutInv</code> <i>boolean</i><br />
<code>end</code><br />
Specification of output of initial inventory. <br />
<code>soutinvacti</code> file name to write out isotope
activities. Default <i>inventory-acti-bq.txt</i>.<br />
<code>soutinvmass</code> file name to write out element
masses. Default <i>inventory-mass-kg.txt</i>.<br />
<code>bOutInv</code> flag to write out the output. Default
<i>False</i> (no output).<br />
</p>

<p>-</p>
