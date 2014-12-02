The [official guide](http://hackvana.com/guide) says minimum solder mask line width and clearance are both 0.1mm (4mil).

Solder mask bridges less than 0.025mm (1mil) wide are discarded outright by the fab.

Wider bridges less than 0.1mm (4mil) may break during fabrication:
![Broken bridges](http://i.imgur.com/n4z5PCP.jpg)

# Solder Mask Registration

Specifically, how well the solder mask layer align onto the copper layer? Apparently typical is ~0.05mm (2mil).

This infers that if you grow the solder mask openings 0.05mm past each pad, the entire pad will always be exposed through the solder mask.

# KiCad Settings

In pcbnew under Dimensions -> Pad Mask Clearance:

* Solder mask clearance - 0.05 millimeters (*this is the expansion value*)
* Solder mask min width - 0.1 millimeters
