Welcome to the divecmd wiki!

This is how I use divecmd to analyse my dives on Mac OSX Sierra.

Assuming you've already imported your data from your dive computer, you'll want to analyse your dives and figure out how [geng](https://goeastyoungwoman.wordpress.com/2008/07/24/an-innovative-method-for-learning-thai-part-1/) you were that day.

1. First create a directory for the day's dive and dump the imported data saved as XML file in that directory. e.g.: Source/divecomputer/19.02.2017/19-02-2017.xml
2. Run `divecmd2ps -m mode filename > filename.ps` 
(See [divecmd2grap](https://kristaps.bsd.lv/divecmd/divecmd2grap.1.html) for a full list of **mode options**)
3. Run `open filename.ps` to view files (optional)

4. To merge all Post-Script files together, I found a great script for quickly & easily [merging ps files](https://gist.github.com/LonnyGomes/8574304), which requires you to first have gs installed. (I've adapted the source files with a \*.ps)
`gs -q -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -sOutputFile=merged.pdf *.ps`


(_Note: I use .ps files instead of .pdf files because I'm hopelessly married to Mac and Mac's groff does not support pdf._) 
