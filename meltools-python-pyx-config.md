Configuration file is formatted in the following form:

`keyword` _value_

Supported keywords in all pyx scripts are:

**sptf** file name of the melcor binary plot file (MELPTF default)

**iStart** plot record number to start with (default = 0, i.e.: start with the first record).

**iStop** plot record to stop with (default = 0, i.e.: go to the end).

**iStep** plot every `iStep`th record (default = 1, i.e.: plot all records).

**sTitle** Text to be shown in the chart title.

**spdfdir** folder to put single page pdfs.

**spdffn** file name of joined pdf (it is put into pdf subfolder).

**iClean** default value **0**: pdf files in the `spdfdir` from previous run are kept, **1** files in `spdfdir` are all deleted at the start of the script. 

**bPrintOpt** check output of configuration options to the console; `True` print options, `False` do not.

**noutfdig** number of digits in numbering of single page pdf files (used as filename, zeros are added from left). Default is 4.

**sunits**  PyX units, change `xscale` accordingly

**xscale**  larger value -> smaller text

For `cor-volf.py`:

**lCompList** space separated list of components to plot in `cor-volf.py`. Default: fu cl cn ss ns pb pd mb1 mp1 mb2 mp2.

**lCCompList** space separated list of colors to plot components in `cor-volf.py`. Colors are assigned to components in the same order as in `lCompList`, both lists should have the same number of items. Default: Red YellowGreen RoyalBlue OliveGreen Violet Yellow Dandelion Lavender Orchid Maroon Brown. For complete list of colors available in `pyx.color.cmyk.*`, see [PyX](http://pyx.sourceforge.net) manual.

**scvDown** space separated list of numbers of CVHs representing downcomer for `cor-volf.py`. No default. If not provided downcomer volumes are not included in the plot.

For `cor-tlh.py`:

**xRVESS**      radius of the vessel

**xRVLH**       radius of the lower head

**nlh2**        number of temperature points - isolation

**nlh1**        number of temperature points - steel

**dzlh2**       spherical vessel wall thickness - isolation

**dzlh1**       spherical vessel wall thickness - steel

**dzrv2**       cylindrical vessel wall thickness - isolation

**dzrv1**       cylindrical vessel wall thickness - steel
 
**ntlp**        lower plenum top node

Optionally, specific parameters for cor-tlh.py can be provided in pickle file, e.g.: 

  `f=open("cor_to_lhead.pickle",'wb')`<br />
  `pickle.dump(lz,f)`<br />
  `pickle.dump(.lr,f)`<br />
  `pickle.dump(ntlp,f)`<br />
  `pickle.dump(dzrv1,f)`<br />
  `pickle.dump(dzrv2,f)`<br />
  `pickle.dump(dzlh1,f)`<br />
  `pickle.dump(dzlh2,f)`<br />
  `pickle.dump(nlh1,f)`<br />
  `pickle.dump(nlh2,f)`<br />
  `pickle.dump(rvlh,f)`<br />
  `pickle.dump(rvess,f)`<br />
  `f.close()`<br />

For `cvh-liqlev.py` or `cvh-tvap.py`:

**x00**         horizontal offset for all the cvh volumes in `cvh-*` plots

**xra**         size of arrow heads in arrows representing flow paths

**ztics**       list of floats, ticks of _z_ axis for `cvh-*` plots

**xtics**       list of floats, ticks of _x_ axis for `cvh-*` plots (no _x_ axis is plotted when omitted)

**ttics**

For `cvh-tvap.py`:

**dxtscale**    temperature scale thickness

**x0tscale**    temperature scale left position in the horizontal direction

**lHSlal** list of HS elevations

For `cor-tz.py`:

**lSerTit**     list of titles for series in tz charts
      
**lVars**       list of variables for cor-tz plot
      
**lRing**       list of ring numbers for cor-tz plot (same number as lVars)

