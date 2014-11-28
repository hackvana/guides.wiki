# Drill Sizes

* The drill size shown in the PCB editing software, and in any gerbers, is the finished hole size (ie a 0.3mm "drill hole" means attempt to create a 0.3mm diameter hole).

* Minimum drill size is 0.3mm standard, 0.25mm or 0.2mm cost extra. (as per [the official guide](http://hackvana.com/guide)).

# Annular Ring

The annular ring is the ring of copper around a drilled hole, making a "via" or a through-hole pad. For vias this is often referred to as the "via size" or sometimes the "outer diameter"

* 0.6mm is a sensible minimum annular ring size, when using a 0.3mm drill.

The [IPC-2221A Standard calculates minimum annular ring size as](http://www.ohwr.org/issues/346) as:
```
(Hole Size) + (Min Ring Border)*2 + (Tolerance)
```
For a 0.3mm drill hole, this would be:
```
0.3 + 0.05*2 + 0.2 = 0.6mm
```

# Open vs Tented vias 

Hackvana has a blog post explaining "tented" vs "open" vias (ie vias with or without solder mask covering them), and some of the related issues: http://hackvana.blogspot.com.au/2014/05/via-sizes-and-soldermask.html
