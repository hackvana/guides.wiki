* The drill size in the gerber (and referenced in the [hackvana guide](https://docs.google.com/document/d/1p6FH25ltGpzJQ5_8fbflDukqEKghiEcpuhJpngth2Is/edit)) is the finished hole size (ie a 0.3mm "drill hole" will create 0.3mm hole).

* Minimum drill size is 0.3mm standard, 0.25mm or 0.2mm cost extra.

* 0.6mm is a sensible minimum size via/pad annular ring size, when using a 0.3mm drill. Annular ring size (ie the copper ring around the hole to make a via or a pin hole) is also important.

  The [IPC-2221A Standard calculates this as](http://www.ohwr.org/issues/346) as
  `(Hole Size)+(Min Ring Border)*2+(Tolerance)` which in this case would be
  `0.3 + 0.05*2 + 0.2 = 0.6mm`.

* Hackvana has a blog post explaining "tented" vs "open" vias (ie vias with or without solder mask covering them), and some of the related issues: http://hackvana.blogspot.com.au/2014/05/via-sizes-and-soldermask.html
