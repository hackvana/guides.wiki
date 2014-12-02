This page refers to the radio frequency or controlled impedance properties of Hackvana's PCB materials.

(What's described below are the properties of the standard/common FR4 boards if you make no special requests. If you want special RF stackup for controlled impedance then this is often possible but you should talk to Hackvana directly, and ask for a particular set of controlled impedance requirements.)

# Board Stackup

See the [official guide](http://hackvana.com/guide) for the standard stackup options.

Note that the dimensions shown in the guide slightly overestimate the prepreg width, as the total width of the board also includes the copper layers. If you need controlled impedance within this kind of margin of error, it's best to talk directly to Hackvana.

# Prepreg/Laminate Properties

The FR-4 laminate typically used by Hackvana is [Kingboard KB-6160 (PDF)](http://www.kblaminates.com/up/new/KB-6160-6160A-6160C.pdf).

Typical dielectric constants for KB-6160 (from above datasheet)

Freq    | E(r)
--------|------
1 MHz   | 4.58
5 MHz   | 4.5
50 MHz  | 4.4
100 MHz | 4.35

(All values apart from @1MHz are inferred from the data points shown in the chart on page 2.)
