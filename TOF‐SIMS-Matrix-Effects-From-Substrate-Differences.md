Differences in the underlying nature of the surface being analyzed can cause large variations in intensities not due to real concentration effects.  The following ion images show examples of matrix effects where thin layers and trace elements are present on the surfaces of different substrates.  The samples include Au pads surrounded by a field of alumina.  Both the gold and the alumina are thicker than the collision cascade depth and thus any underlying layers do not affect the SIMS analyses.

#### Figure: Ion images from a 30 KeV Bi<sub>3</sub><sup>+</sup> positive ion analysis of as received gold pads (first area) surrounded by alumina (data courtesy of Daniel Bilich, Western Digital).
 
<img width="854" height="170" alt="image" src="https://github.com/user-attachments/assets/a23fb76c-e46c-41a7-97a4-6c765cb4707a" />

In this first set of images, the total ion yield is shown to be much greater at the Au pads than in the surrounding areas.  This is true despite the fact that the signals that can be attributed to the gold itself (e.x. Au<sup>+</sup>) are not very intense.  This is due to the greater density of the Au, which results in a shallower collision cascade enhancing both sputter rate of the surface material and increased ionization of the sputtered material increased by a higher secondary electron yield.  Hydrocarbon signals (shown), and the total organic spectrum (not shown) are enhanced on the Au surface relative to the alumina despite the fact that this adventitious organic material is almost certainly present at similar levels on the Au and the alumina.

#### Figure: Ion images from a 30 KeV Bi<sub>3</sub><sup>+</sup> positive ion analysis of 30 KeV Bi/Mn LMIG etched gold pads (first area) surrounded by alumina (data courtesy of Daniel Bilich, Western Digital).

<img width="854" height="170" alt="image" src="https://github.com/user-attachments/assets/98b126a0-e252-4f57-b840-9477a21af48f" />

Au, despite being a noble metal, gains a thin oxide when air exposed.  When a light sputter etch (in this case, using the BiMn source) removes this oxide, there is no longer any barrier to [neutralization](https://github.com/mikee9265/SIMS-Wiki/wiki/TOF%E2%80%90SIMS:--Secondary-Ion-Formation-and-Loss#secondary-ion-loss) of secondary ions by electrons present in the conduction band of the gold.  The loss of the organic signals is understandable (the adventitious organic material was either sputtered away or at the least sputter damaged so as to no longer have intact ionizable species), but even the Au<sup>+</sup> signals are almost completely lost, despite the fact that the underlying gold is more exposed and thus Au is at a higher concentration at the surface.

Because of the way these samples were processed, there are localized alumina and titanium oxide particles on the surface.  A reduced surface at these particles will not be exposed by a light sputter etch, and indeed, the alumina and Ti on the gold will be sputter cleaned and thus the surface concentrations of Al and Ti on the gold pads will increase with the etch.  There is no issue with secondary ion loss due to electron transfer from a conduction band at these particles, and so the signals for Al and Ti on the gold pads indeed brighten on etch.

There is a small region of one of the pads where the Au plating was incomplete and there is exposed the underlying Cu.  The total ion signals from the exposed Cu remain higher than in the surrounding areas after etch, likely because there is still some Cu oxide remaining in the area (the Cu oxide will be much thicker than that of the Au).

#### Figure: Ion images from a 30 KeV Bi<sub>3</sub><sup>+</sup> positive ion analysis of as received gold pads (second area) surrounded by alumina (data courtesy of Daniel Bilich, Western Digital).

<img width="858" height="170" alt="image" src="https://github.com/user-attachments/assets/e6decdee-95b3-40fd-a9d5-72867a2cb2f2" />

In this second region, the analysis before etch shows that one of the pads completely failed to be Au plated.  The results described for the sample above are largely replicated for this region of the sample.

#### Figure: Ion images from a 30 KeV Bi<sub>3</sub><sup>+</sup> positive ion analysis of 20 KeV Ar<sub>~1000</sub> GCIB etched gold pads (second area) surrounded by alumina (data courtesy of Daniel Bilich, Western Digital).

<img width="856" height="170" alt="image" src="https://github.com/user-attachments/assets/3605333f-ab49-4c69-83b3-f4cf949d8f6a" />

This region was etched with the GCIB beam.  The result still shows the effects of the loss of oxide on the Au pads, but the oxide on the exposed Cu is now more fully intact, and thus the Cu signal remains strong after the etch.

Because these kinds of matrix effects tend to affect all ions similarly, a trick for presenting data of this sort to less knowledgeable collaborators and customers is to divide the ion images by the total ion image.  This requires the analyst to first multiply the ion images by a sufficiently large scalar (1000 usually works) before dividing the ion images by the total ion image so that the values at each non-zero pixel end up being greater than 1.  This sort of manipulation often alleviates the worst of the substrate induced matrix effects, but care should still be taken in the evaluation of the results.