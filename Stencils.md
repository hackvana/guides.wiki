# Solder paste stencils 

Originally, radios and other electronic equipment were all hand-soldered.  With the rise of PCBs using through-hole components, assembly was done with wave soldering.  Now with most commercial designs using surface mount components, soldering is done in reflow ovens.  Solder paste (a mix of microscopic solder balls and liquid flux) is placed on component pads using a solder paste stencil, then components are put into place, followed by reflow.  During reflow the solder balls meld and form a strong bond between component and pad.

Solder paste stencils have holes in them called apertures.  Solder paste stencils can be made of several different materials, and in several different ways.

The solder paste stencils provided by Hackvana are made of stainless steel, and the apertures are cut by laser.  Stencils are offered in thicknesses of 0.15mm, 0.12mm and 0.10mm. 

Aperture data is usually stored in a file ending with GTP (Gerber Top Paste) for the top side of the board, or GBP (Gerber Bottom Paste) for the bottom side of the board.  The file may also contain other information, such as a stencil border, and the location of holes for tooling pins, if needed.  The other information might also be in separate files.

When assessing your order, the stencil factory follows these steps:

1. They check your input files for readability.
1. They apply heuristics to match your aperture data to known component sizes.
1. They calculate the optimum paste volume and shape for each pad:
    1. To prevent solder bridges, aperture size may be reduced.
    1. To get good joints, aperture size may be increased.
    1. To help with paste release, the shape of the apertures can be modified a little.  For example, the ends of rectangular apertures for IC pads are rounded.

    If you haven't specified a stencil thickness when you order, the factory will choose the optimum thickness and adjust apertures to be the optimimum shape and size.  If you've specified the thickness, only the shape and size is altered.

1. The stencil factory also [segments](http://www.planetanalog.com/document.asp?doc_id=527554) and reduces the paste area of large pads.
1. A PDF and gerber file of these modifications is generated for review.  We check this file against your original to make sure the stencil factory's version isn't a regression on your version, for example, missing apertures or missing border.
1. The stencil factory cuts the stencil with a laser-powered stencil cutter.
1. [Electropolishing](http://en.wikipedia.org/wiki/Electropolishing) is done (if your stencil requires it).
1. Identifying text may be etched onto the stencil.
1. Your stencil is shipped out.

# Electropolishing

Surface tension makes solder paste stick to things.  It sticks to the sidewalls of the aperture, and it sticks to the pads on the PCB.  When the stencil is lifted, the paste should stay on the pad.  If the sidewalls of the aperture are too rough, the paste will stay in the stencil.  As an extra process (+USD15) during stencil production, electropolishing smooths the sidewalls of the aperture, which helps with paste release.  As apertures get smaller, the ratio of sidewall area to pad area increases, so electropolishing is recommended for designs with ICs of 0.5mm pitch (and finer) and 0402 passives (and smaller).

# Sizing your apertures

Solder paste apertures should in general be a little smaller than the pads, otherwise you're going to end up with too much paste, which will potentially lead to bridges.  If your solder paste apertures are the same size as the pads, it's usually an indication that you haven't yet sized these apertures properly: they're still the default (and usually, not desirable) size.

The definitive reference for sizing of solder paste stencil apertures is IPC-7525B.  If you don't have this standard, there are plenty of good articles on the net.  For example, as a very rough guide to sizing for chip pins, see page 8 of this [SMTA article](http://www.smta.org/chapters/files/carolinas_chapter_smta_feb11a.pdf).

In general, passives have larger pads than IC pins and will need a smaller aperture to pad ratio.

The best reference is the datasheet for each individual component, which should show the recommended land shape and size for that component, for a range of stencil thicknesses.

# Stencil8

TODO

# Cleaning your stencil

After use, there'll be solder paste on the surface of the stencil, and in the apertures.  How to clean it?

We suggest using IPA (isopropyl alcohol). 

Place a paper towel under the stencil, then use a toothbrush dipped in IPA to loosen the paste.  The IPA and paste will be absorbed by the paper towel.

After all the paste is gone, you can polish the stencil with a lint-free spectacles cleaning cloth.

If you are concerned about fibres from the paper towel, you might use something like Kimwipes, or a non-woven absorbent towel.

# Stencil styles

Most of the stencils we supply are frameless.  That is, a thin sheet of stainless steel.  Our frameless stencils are USD30.  The maximum stencil size is 28x38cm, and the area within that sheet that can have apertures is 19x29cm.

If your boards will have components mounted by an assembly company, you may need a framed stencil, which looks like this:

![A framed stencil](http://i.imgur.com/0Aknu.jpg)

We can also supply framed stencils.  Here's a list of sizes, prices and weights.

| Model | Frame size (cm×cm) | Aperture area size (cm×cm) | Price (USD) | Weight (kg) |
|-------|--------------------|----------------------------|-------------|-------------|
| 1 | 37×47 | 19×29 | USD50 | 1.5 |
| 2 | 30×40 | 14×24 | USD50 | 1 |
| 3 | 42×52 | 24×34 | USD54 | 1.8 |
| 4 | 45×55 | 27×37 | USD63 | 2 |
| 5 | 58.4×58.4 | 38×38 | USD65 | 3.2 |
| 6 | 55×65 | 35×45 | USD66 | 3.5 |
| 7 | 73.6×73.6 | 50×50 | USD72 | 5 |
| 8 | 40×60 | 22×40 | USD58 | 2.5 |
| 9 | 40×80 | 22×60 | USD62 | 3.5 |
| 10 | 40×100 | 22×76 | USD63 | 4 |
| 11 | 28×38 Frameless | 19×29 | USD30 | 0.2 |
| 12 | 50×80 | 32×60 | USD65 | 3.5 |
| 13 | 40×120 | 22×100 | USD66 | 6 |
| 14 | 40×140 | 22×120 | USD70 | 7 |
| 15 | 50×120 | 32×100 | USD68 | 7 |
| 16 | 50×140 | 32×120 | USD72 | 8 |
|-------|--------------------|----------------------------|-------------|-------------|

