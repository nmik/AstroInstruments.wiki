# Polarization       

Polarization, which describes the alignment of photons' electric field vectors, can be used to probe the nature of emission processes and the system geometry of astrophysical sources. As a Compton telescope, *COSI* is inherently sensitive to gamma-ray *linear* polarization in its bandpass. Data Challenge 3 includes a first version of *COSI*'s polarization analysis software, including two approaches: the azimuthal scattering angle distribution (ASAD) method and the Stokes parameters method.        

The polarization analysis tools will be made more sensitive and comprehensive in future Data Challenges, including a maximum likelihood method using forward-folding.        

## Compton Polarimetry       

Compton telescopes are sensitive to polarization because photons are more likely to Compton scatter in a direction perpendicular to their electric field vector, making Compton telescopes sensitive to polarization. The Klein-Nishina equation, which describes the differential cross-section, or likelihood, of photons scattering with free electrons               
$$\frac{d\sigma}{d\Omega} = \frac{r_0^2}{2} \left( \frac{E^\prime}{E_\gamma} \right)^2 \left( \frac{E_\gamma}{E^\prime} + \frac{E^\prime}{E_\gamma} - 2\sin^2{\phi}cos^2{\eta} \right)$$        
demonstrates this, where $r_0$ is the classical electron radius, $E_\gamma$ is the energy of the incoming photon, $E^\prime$ is the energy of the Compton-scattered photon, and $\eta$ is the scattering angle measured with respect to the incoming photon's electric field vector. The cross-section is maximized when the scattering angle is perpendicular to the photon's electric field vector ($\eta=90^\circ$) and minimized when the scattering angle is parallel to the electric field vector ($\eta=0^\circ$).      

This makes it possible to determine the polarization using the measured distribution of scattering angles. When a source is polarized, the distribution of scattering angles is expected to be sinusoidal, with the peaks corresponding to directions perpendicular to the incoming photon's electric field vector. For an unpolarized source, the scattering directions are random, producing a uniform distribution.             

However, a realistic detector has preferred scattering directions due to its geometry, and the distributions of scattering angle for polarized and unpolarized sources will not be perfectly sinusoidal and uniform, respectively. This makes it important to have a very good understanding of the instrument response in order to accurately measure polarization.        

A polarization measurement includes the polarization fraction, which is sometimes called polarization level or polarization degree, and the polarization angle. The polarization fraction is the fraction of photons from a source that are polarized. The polarization angle describes the direction of the photons' electric field vector, based on some convention. The [IAU convention](https://lambda.gsfc.nasa.gov/product/about/pol_convention.html) is the standard which is typically used to define polarization angle. *cosipy*'s polarization tools include methods for transforming between different conventions, including the spacecraft frame conventions used in MEGAlib.         

The minimum detectable polarization (MDP) describes the minimum polarization fraction for which significant detection can be made by a particular instrument for a given source. The 99\% confidence MDP is given by       
$$ \text{MDP_{99\%}} = \frac{4.29}{\mu_{100}} \frac{\sqrt{N_s + N_b}}{N_s}$$       
where 4.29 is the coefficient corresponding to 99\% confidence, and $N_s$ and $N_b$ are the number of source and background counts, respectively. A source with a fitted polarization fraction greater than its MDP has measurable polarization. However, only an upper limit can be placed on the polarization of a source with a fitted polarization fraction smaller than its MDP, and its polarization angle cannot be constrained. 

## Azimuthal Scattering Angle Distribution Method       

The simplest, and most intuitive, way to measure polarization is directly through the distribution of scattering angles. *COSI* measures the scattered photon direction of each photon it detects. The angle between the scattered photon direction and a chosen reference axis, projected into the plane of the incoming photon's electric field vector, is known as the azimuthal scattering angle and is calculated for each photon. The azimuthal scattering angles of the data are binned to produce a raw ASAD.        

**add figures**     

The same is done for a model of the background, and the background ASAD is subtracted from the total ASAD to produce a raw ASAD of the source only. Simulated unpolarized and 100% polarized ASADs for an otherwise equivalent source with the same flux, sky position, and spectrum are created. These are used to account for instrumental effects and characterize the instrument's sensitivity to the source's polarization. To do this, the expected counts in each azimuthal scattering angle bin are determined using the detector response. The measured source ASAD and simulated 100% polarized ASAD are both divided by the simulated unpolarized ASAD to correct for instrumental effects.        

Both corrected ASADs are fit with a more generalized version of the probability distribution function that follows from the Klein-Nishina equation        
$$f(x) = A - (B \Cos{(2 (\eta - C))})$$         
where $x$ is the azimuthal scattering angle measured with respect to a reference axis in the plane of the incoming photon's electric field vector, and $A$, $B$, and $C$ are the fitted parameters. The polarization fraction and angle can be calculated from the parameters of the fits. The modulation of the 100% polarized ASAD, which is used to convert the amplitude of the sinusoidal fit of the source's ASAD to a polarization fraction, is given by        
$$\mu_{100} = \frac{\hat{B}_{100}}{\hat{A}_{100}}$$         
where $\hat{A}_{100}$ and $\hat{B}_{100}$ are the fitted values of the parameters for the 100\% polarized ASAD. Then, the polarization fraction of the source is        
$$\Pi = \frac{1}{\mu_{100}} \frac{\hat{B}}{\hat{A}}$$        
and the polarization angle is         
$$\eta_0 = \hat{C}$$       
where $\hat{A}$, $\hat{B}$, and $\hat{C}$ are the fitted values of the parameters for the measured source ASAD.     

The sensitivity of the ASAD method is limited because only the scattered photon direction is used, and it is projected down onto only one axis, the azimuthal scattering angle. However, *COSI* also measures the energy and Compton scattering angle of each photon, and the scattered photon direction is described by two parameters, making up the Compton data space. As can be seen in the Klein-Nishina equation above, the scattering direction is dependent on the photon's energy and Compton scattering angle, not only the azimuthal scattering angle. By only fitting the azimuthal scattering angle, we are losing information, making the fit less sensitive than *COSI*'s measurements allow. The analysis can be made more sensitive by performing a maximum likelihood polarization fit in the Compton data space ([Krawczynski, 2011](https://ui.adsabs.harvard.edu/abs/2011APh....34..784K/abstract), [Lowell et al., 2017](https://ui.adsabs.harvard.edu/abs/2017ApJ...848..120L/abstract)). In Data Challenge 4, *cosipy* will include a forward-folding polarization fitting method, using *threeML*. 

## Stokes Parameters Method      

The Stokes parameters are a convenient and powerful way to characterize the polarization state of electromagnetic radiation, particularly for linear polarization. By definition, they describe the intensity and polarization of a beam through four quantities: I, Q, U, and V. For linear polarization, the parameters Q and U contain the essential information about the polarization direction and fraction, while V captures the circular polarization component (which is often negligible in many astrophysical scenarios).

### Linear Polarization in Terms of Stokes Parameters

The Stokes parameters (\(I\), \(Q\), \(U\), \(V\)) offer a convenient way to describe the polarization state of electromagnetic radiation. For **linear** polarization in particular:

- \(I\) is the total intensity (i.e., the sum of the intensities over all polarization states).
- \(Q\) and \(U\) describe linear polarization.
- \(V\) describes circular polarization (often negligible in many astrophysical scenarios).

A fully polarized beam can be visualized as an electric field vector oscillating in a single plane, and the relevant Stokes parameters for such a beam are \(I\), \(Q\), and \(U\). The polarization fraction \(\Pi\) and polarization angle \(\eta_0\) (with respect to some reference axis) can be extracted from \(Q\) and \(U\) by:

\[
\Pi = \frac{\sqrt{Q^2 + U^2}}{I}, 
\quad 
\eta_0 = \frac{1}{2} \tan^{-1}\!\Bigl(\frac{U}{Q}\Bigr).
\]

Here, \(\eta_0\) may be defined according to the [IAU convention](https://lambda.gsfc.nasa.gov/product/about/pol_convention.html) or another specified reference system.

### Visualizing Polarization with Q(U) Charts

A useful way to **visualize** the linear polarization state is to plot \(U\) versus \(Q\). In such a **Q(U) chart**, each point represents a measurement of the Stokes parameters \(Q\) and \(U\). The distance of the point from the origin gives an indication of the **magnitude** of the polarization, while the **angle** it makes with the \(Q\)-axis corresponds to the polarization angle.

- **Radius and Polarization Fraction**  
  The distance from the origin in the Q(U) plane is \(\sqrt{Q^2 + U^2}\). This quantity, when compared to \(I\), yields the polarization fraction \(\Pi\):
  $$ \Pi \;=\; \frac{\sqrt{Q^2 + U^2}}{I} $$
  
- **Polarization Angle**  
  The position angle of the point in Q(U) space is:
  $$ eta_0 \;=\; \frac{1}{2} \,\tan^{-1}\!\Bigl(\frac{U}{Q}\Bigr) $$
  This angle \(\eta_0\) is typically defined relative to a chosen reference axis (e.g., the IAU convention).

- **Uncertainties and Confidence Regions**  
  When uncertainties in \(Q\) and \(U\) are accounted for, they can be displayed as **error ellipses** (or circles if uncertainties are isotropic). The size and shape of these ellipses provide a visual sense of the confidence level for the measured polarization state.

- **Physical Interpretation**  
  - A measurement lying far from the origin indicates a high linear polarization fraction.
  - A point lying close to the origin indicates weak (or zero) linear polarization.
  - The sign and relative magnitudes of \(Q\) and \(U\) reveal the *orientation* of the electric field vector.

In practice, Q(U) charts are especially helpful for rapidly assessing the **direction** and **degree** of polarization in an observation, and for comparing different datasets (e.g., source vs. background, or different energy bands) in a straightforward 2D representation.

**add figure Q(U) chart**   