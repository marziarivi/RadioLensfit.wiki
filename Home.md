# RadioLensfit

The radio telescope configuration is set at the beginning of the main() function for SKA1-MID. The source catalog is generated according to the galaxy parameters distributions.


**Version 1.0 - single galaxy at the phase centre**

<code> RadioLensfit.x \<filename u-coord\> \<filename v-coord\> \<nge\> \<shear1\> \<shear2\> \<flux-cut\> </code>

- nge*10 galaxies will be simulated with flux larger than \<flux-cut\> [in muJy].
- **g** = (g1,g2) is the shear to apply to the ellipticity of each galaxy.
- Coordinate files are assumed to be txt containing one coordinate per line.

**Version 2.0 - many galaxies in the field of view**

<code> RadioLensfit.x \<filename u-coord\> \<filename v-coord\> \<flux-cut\>  \<shear1\> \<shear2\>  </code>

The number of galaxies is dependent on the flux prior and flux-cut.