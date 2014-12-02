The [official guide](http://hackvana.com/guide) says minimum solder mask line width and clearance are both 0.1mm (4mil).

# Solder Mask Registration

Specifically, how well the solder mask layer align onto the copper layer? Apparently typical is ~0.05mm (2mil).

This infers that if you grow the solder mask openings 0.05mm past each pad, the entire pad will always be exposed through the solder mask.

Note that you can choose a lower expansion value than 0.05mm - for example if you want to have solder mask divisions between pads and a higher expansion value would make the "slivers" of solder maks between pads less than the 0.1mm minimum width. The tradeoff risk is that the exposed pad may end up up to 0.05mm smaller or offset in any given dimension.

# KiCad Settings

In pcbnew under Dimensions -> Pad Mask Clearance:

* Solder mask clearance - 0.05 millimeters (*this is the expansion value*)
* Solder mask min width - 0.1 millimeters
