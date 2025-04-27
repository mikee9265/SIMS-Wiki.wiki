Once the primary ions strike the sample, secondary ions are formed. The instrument needs to gather, focus, separate, and measure these ions. The ions are emitted from the surface with a variety of energies, and they fly off in varied directions.

Fortunately, their energy range is reasonably low; most have much less than 100 eV. Atomic ions have a larger energy distribution than inorganic clusters, molecular ions, and their fragments. 

#### Figure:  Silicon secondary atomic and cluster ion energy distributions

<img width="270" alt="image" src="https://github.com/user-attachments/assets/77b111b1-08f1-4c38-b1f6-b0ffd2e547ad" />

#### Figure:  Secondary a) atomic, b) molecular fragment, c) molecular ion energy distributions

<img width="278" alt="image" src="https://github.com/user-attachments/assets/1aea1a26-e781-494d-b9d7-24a86fbe9b8b" />

Differences in the energies of these different ion types can lead to slight differences in their mass calibration in the spectra due to the limitations of TOF-SIMS spectrometers energy/angular emission angle compensation.

The ideal scenario is that the secondary ion trajectory begins speeding along the normal to the surface, directly into the aperture through which it is being extracted.

#### Figure:  Diagram of an ideal secondary ion extraction scenario

![image](https://github.com/user-attachments/assets/e0b8a4c1-7262-4080-97f4-26422244f20e)

From a flat surface, the emission tends to be in something like a cosine distribution relative to the sample normal. 

#### Figure:  Secondary ion angular emission distributions

<img width="537" alt="image" src="https://github.com/user-attachments/assets/130357bc-4af3-437a-86de-a37c834d9eab" />

That is, most ions will be emitted nearly normal to the surface, with an ever-decreasing number being emitted at higher angles. However, in the presence of the sample topography ion emission can end up being forced away from the sample normal to the surface. 

#### Figure:  Diagram of an ideal secondary ion extraction scenario in the presence of sample topography

![image](https://github.com/user-attachments/assets/02472264-bd10-43fa-84e9-f71e6b806fdf)

Capturing these ions for measurement is a bigger problem.

The ideal spectrometer in a TOF-SIMS instrument would manage to capture all of the secondary ions produced at the sample, transmit them without losing one to the detector where every secondary ion is counted and perfectly resolved by mass. One of the strengths of the TOF-SIMS method is that the transmission and detection of secondary ions is very efficient. As a rule of thumb, modern spectrometers will typically transmit and detect on the order of 50 percent of the secondary ions formed at the sample, an impressive number, indeed. The tuning of the instrument can be varied to maximize transmission at the expense of other parameters such as mass resolution, and conversely, transmission can be sacrificed to improve mass resolution.

Mass resolution in the TOF-SIMS is not solely a function of the spectrometer, nor is it constant across the mass range. Mass resolution is defined as the ratio of the mass/charge ratio to the resolving power or resolution at that mass, m/∆m. This latter ∆m is defined in various ways by various people, as the width of the peak at the half way intensity (Full Width at Half Max or FWHM) or at some other named percentage of the peak maximum or the distance between 2 barely separated peaks when the valley between them is sufficiently low (10 or 50 percent). However one defines it, the TOF-SIMS mass resolution varies across the spectrum. At low masses, the mass resolution is primarily affected by the primary pulse width in time, a function of the ion gun and not the spectrometer. At high masses, the effect of the primary pulse diminishes as the absolute time of travel increases. At the highest masses, the spectrometer’s characteristics dominate the mass resolution.

Extraction of secondary ions into the spectrometer proper is done with the use of an electrostatic field, the result of a potential difference that is created between the sample and the extraction optics. The extraction optics are, in effect, a part of the spectrometer design, and so they are discussed, along with the rest of the time of flight mass spectrometers described in this section.

As noted in [previously](https://github.com/mikee9265/SIMS-Wiki/wiki/1.-TOF%E2%80%90SIMS-in-Context#14-tof-sims), once secondary ions have been accelerated so that they have approximately the same energy, all that is needed to measure their mass is to wait. Their times of arrival at the end of an evacuated flight tube can be converted to a mass scale. Unfortunately, as noted above, neither their energies nor their trajectories are exactly the same, and as a result, the mass resolution possible with a linear spectrometer is poor.

The commercial TOF-SIMS systems all have unique designs and differing characteristics that affect experiment design and usage.  There is also a hybrid system with an add on Orbitrap spectrometer which, while not being a TOF instrument is nonetheless used in conjunction with one and thus is described below.

Further information on
- [Reflectron](https://github.com/mikee9265/SIMS-Wiki/wiki/Reflectron) 
- [Triple Focusing Time of Flight Analyzer](https://github.com/mikee9265/SIMS-Wiki/wiki/Triple-Focusing-Time-of-Flight-Analyzer) 
- [J Series](https://github.com/mikee9265/SIMS-Wiki/wiki/J-series)
- [Hybrid SIMS](https://github.com/mikee9265/SIMS-Wiki/wiki/Hybrid-SIMS)