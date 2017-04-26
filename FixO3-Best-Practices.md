# Preamble
The Fixed point Open Ocean Observatory network (FixO3) seeks to integrate European open ocean fixed point observatories and to improve access to these key installations for the broader community. This handbook collects the “best practices” in all phases of the system covering the entire infrastructural chain of data acquisition. It includes recommendations on how to produce high quality data aiming towards common methodologies and protocols within the FixO3 network. Find out more Web: www.fixO3.eu Twitter: @fixO3Project FixO3 is a project financed by the European Commission through the 7th Framework Programme for Research, Grant Agreement 312463 Handbook

This wiki page extracts sections of the FixO3 handbook which collects the “best practices” in all phases of the system covering the entire infrastructural chain of data acquisition.
Find out more Web: www.fixO3.eu Twitter: @fixO3Project FixO3 is a project financed by the European Commission through the 7th Framework Programme for Research, Grant Agreement 312463

# 5: Quality control procedures and data correction

## 5.2: Data correction
The objective here is to address the most common data qualification methods used for
physical and biogeochemical data acquired from autonomous sensors installed on fixed
stations. These qualifications should be applied in post-deployment procedures (second
level correction) in order to correct drifts and to qualify dataset. For physical data (pressure,
temperature, conductivity and currents), a first review has been presented in 2005 with all
Q/C procedures by Kartensen et al. 2005 (ANIMATE report). These procedures are still
relevant and should be used as best practices for mooring sites.
In this paragraph, we focus essentially on correction methods that should be applied for
biogeochemical essential climate variables recently implemented in observing system as
FixO3 (oxygen, nitrate, pH, pCO2). The advantage of fixed stations versus Argo floats and
gliders is the opportunity to perform robust comparison with in situ samples collected near
the moorings when recurrent ship visits are possible. If regular ship visits are not possible,
the use of climatology dataset near the fixed stations is also possible under steady state
conditions (e.g. deep waters, no mixing zone, and low concentration level).

Table 5.2a Sensors capacity in the FixO3 stations network

### 5.2.1 Oxygen data correction
Today, thanks to the Argo community efforts, oxygen qualification from optical sensors
(optode) has improved especially due to the new calibration procedure performed by the
manufacturers (multi-points calibration and Stern-Volmer equation). However, it is still
admitted by the scientific community that the optode deployment always presents an offset
around 20 μmol/kg. To correct this offset, we recommend using the last method from
Takeshita et al. (2013). This linear method allows us to determine the slope and offset
coefficients estimated from in situ sampling (Winkler titration) or climatology dataset (World
Ocean Atlas). In sensitive oceanic regions, where seasonal variability is significant, we
recommend to use in situ sampling as reference measurements (before mooring deployment
and collection).

An example of calculations for the optode 3830 has been detailed here:

DOXY [μmol/kg] = C0 + C1DPHASE + C2DPHASE2 + C3DPHASE3 + C4DPHASE4
with Ci = Ci0 + Ci1T + Ci2T2 + Ci3T3
and DPHASE = BPHASE (blue light) considering RPHASE = 0 (red light)

This equation needs 20 sensor-dependant coefficients and calibration at this time was
performed with two points calibrations (0 and 100% saturation).
The more recent optode 4330 (faster time response) offers more accurate oxygen
concentrations but with more complex equations:

Δp = C0 x Tm0 x CalPhasen0 + C1 x Tm1 x CalPhasen1 + ... + C27 x Tm27 x CalPhasen27

Air Saturation(%) = Δp x 100 / [(Nom Air Press – pvapour(T)) x Nom Air Mix]

DOXY [μmol/L] = [C* x 44.614 x Air Saturation] / 100

with CalPhase = f(Tphase) and TPhase = C1Phase – C2Phase (blue-red light)

This equation used 27 calibration coefficients and was reduced to 7 coefficients from Stern-
Volmer equation taking into account the pressure and salinity compensation (Uchida et al.
2008, Bittig et al. 2012, Asaro& McNeil, 2013):

DOXY [μmol/L] = [(C4+C5 x T)/(C6+C7 x TPhase) - 1] / [C1+C2xT+C3xT2]

Since 2012, Aanderaa (XYLEM) performs a multipoint calibration method for the new optode
in order to improve accuracy of Ci and DOXY precision (40 calibration points). However,
after some tests, an offset of oxygen is still observed.


Figure 5.2.1 a: Oxygen measurements through optodes 4330 mounted on Argo floats. The line colors represent
the different floats deployed over 3 days in pool for testing. The dots represent the Winkler in situ sampling. The
mean difference between optodes on floats and Winkler values ranged around 5-12 μmol/L.

Once the optode measurements have been done, it is recommended to proceed to some
corrections. Two methods are usually proposed:

* adjusting the calibration coefficients by using a polynomial fitting model (in situ
Winkler or WOA climatology or pO2 in air are used as oxygen reference value)
* simple linear method to estimate the offset and gain (slope) of oxygen data
(Takeshita et al., 2013).

DOXY_adj [μmol/L] = offset + gain x DOXY [μmol/L]

The second method proposed here is easier and any modifications of calibration coefficients
are necessary. However, a large amount of in situ or climatology data is required to
guarantee the robustness of the optode correction.

Figure 5.2.1 b: Example of polynomial fitting model used to adjust the calibration coefficient of optode (left panel).
To perform this adjustment in situ profile at the deployment is needed (right panel)

Figure 5.2.1 c: Oxygen saturation measured from optode (floats) compared to oxygen climatology dataset from
Takeshita et al. 2013 (WOA climatology comparison is not working in high latitudes areas).


### 5.2.2 Nitrate data correction

The nitrate concentrations (NO3 ) in seawater can be obtained from optical sensors by using
UV absorption technology (e.g. ISUS, SUNA, Johnson and Coletti, 2002). Currently, several
methods are available for the deconvolution of the NO3 from the observed spectrum. The
most widely used is the Temperature Compensated Salinity Subtracted (TCSS) algorithm
which take into account the observed salinity and subtracted to the total absorbance and a
temperature-dependant correction of seawater extinction coefficient (Sakamoto et al. 2009).
Recently, a Temperature Compensated Salinity Subtracted (TCSS) algorithm has been
developed for the deconvolution of nitrate concentration from the observed spectrum, taking
into account the observed salinity and subtracted to the total absorbance and a temperature-
dependant correction of seawater extinction coefficient (Sakamoto et al. 2009).

A(λ) − S x ESWtis(λ) = NO3 x ENO3 (λ) + α 1 + α 2 x λ

S x ESWtis(λ) = seawater absorption with T correction

NO3 x ENO3 (λ) = nitrate absorption

However, this method is sensitive and problematic in the Mediterranean Sea where low NO3
(0-9μM) and high salinity content (37-38.6) are observed (D’ortenzio et al., 2012; Pasqueron
de Fommervault et al. 2015). Recently, an improved algorithm was developed and
substantially improved the NO3 estimation in the Mediterranean Sea (Pasqueron de
Fommervault et al., 2015). Major changes in the algorithm are:

* Treating the wavelength offset (wl, see Sakamoto et al., 2009 for details) as a
tuneable parameter (Johnson, 2014): correction of bias in NO3 above about 20°C
* Considering the vertical lag between the CTD and the NO3 sensor (only in the case
of the SUNA) by interpolating T and S at the depth of the SUNA (~ 1.5m): spikes
removal in the thermocline
* Application of a pressure-dependent correction to the bromide spectrum: better
estimation of NO3 at depth
Regarding item (3) it was, indeed, observed that NO 3 at 1000m could be underestimated up
to 60% in the Eastern Mediterranean. An empirical correction of 2% per 1000 dbar on the
seawater absorption coefficient was decided:

ESW(λ,Tis,P) = ESW(λ,Tis,P)x [1−0.02 x P/1000]

The SUNA sensor still undergo offset and temporal drift which can be corrected by
comparing with climatological values at depth (http://www.seasiderendezvous.eu)

Figure 5.2.2 a.: Example of nitrate measurements from Argo float in the NW Mediterranean Sea (lovbio068d) at
cycle 73 (15 March 2015). The black line represents the raw data transmitted in real-time (RT). The blue line, the
nitrate adjusted in RT (offset correction) and finally the red line the nitrate adjusted in delayed mode (pressure,
offset and drift correction).

D'Ortenzio F, Antoine D, Martinez R, d'Alcala MR (2012) Phenological changes of oceanic phytoplankton in the
1980s and 2000s as revealed by remotely sensed ocean-color observations. Global Biogeochem Cy 26 | doi:
10.1029/2011gb004269.

Pasqueron de Fommervault O, et aL. (2015) Seasonal variability of nutrient concentrations in the Mediterranean
Sea: Contribution of Bio-Argo floats. J Geophys Res-Oceans 120 | doi: 10.1002/2015JC011103.

Sakamoto, C. M. K. S. Johnson, and L. J. Coletti, (2009) An improved algorithm for the computation of nitrate
concentrations in seawater using an in situ ultraviolet spectrophotometer. Limnol. Ocean- ogr. Methods, 7, 132–
143.

### 5.2.3 Field data correction of pCO2 optodes
pCO2 optodes from Aanderaa have been used in a wide range of applications from shallow
water lake, coastal and aquaculture measurements to deep water deployments on fixed or
moving (gliders) platforms. The main advantages of these sensors include good long term
stability once they have been deployed, compact size and low power consumption, 6000 m
pressure rated and low pressure hysteresis. The main disadvantages are the difficulty to get
them well calibrated, relatively slow response time and unknown stability over longer
deployment period than 12 months. Before start using these sensors there are limitations
that the end user need to be aware of including:

* They cannot be used in environments where there is H2S which is normally found in
anoxic (no O2 ) environments. H2S will irreversibly contaminate the sensor foils.
* The sensor cannot be allowed to dry out. A cap with water in it will have to be placed
on the sensor whenever it is in air.
* The sensor has slow response (5 min) and has to be used with caution in profiling
applications.

To obtain high accuracy data the end user will have to take high quality water samples for
field adjustment sometime during the deployment. Preferably DIC and Alkalinity to calculate
pCO2. It is recommended to always measure O2 (with optode) in parallel, this give quality
control and a better understanding of the ongoing processes. As can be seen from the
calibration figure below (example from Atamanchuk et al., 2014) pCO2 optodes, just like
68other optodes, does not have a linear response with respect to solute concentration and
temperature. For field correction, if a multipoint calibration has been performed, the whole
calibration plane can however be moved up or down using just one reference point.

Figure 5.2.3a: Typical multipoint calibration curve for pCO2 optode from Atamanchuk et al. (2014). For field
adjustments the whole plane can be moved up or down using just one/some reference points.

One simple and approximate field method for single point referencing of a pCO2 sensor
before and after deployment is to place the sensors in constantly air-bubbled water, e.g. with
aquarium pump, with approximately the same salinity as at the deployment site. This should
be done in an environment that is open to the atmosphere. Doing this inside a laboratory
should be avoided since there could be large changes in CO2 depending on the number of
people and activities in the room. As a reference for the concentration in the bubbled water
the atmospheric concentration (normally around 400 μatm), which is specific for the region
and season, can be used.

The recommended steps of sensor handling to obtain higher quality long-term field
measurements are the following:

1. After calibration put the sensor in water that has similar salinity (±5 psu) as the water
in which it will be deployed.
2. Keep the sensor wet at all times until it is submerged. For longer storage the black
cap + sponge delivered with the sensor can be used. Tape around the lower edges
of the cap to prevent water from escaping. To keep the sensor wet also just before
deployment place toilet paper soaked in seawater of the right salinity on the foil. This
paper will dissolve and be washed away when the sensor enters the water.
3. Let the sensor acclimatise (possible osmotic effects) for at least three days before
taking reference water samples for adjustment. If possible, deploy O2 optode and
Salinity sensor close to the pCO2 optode. The normal reverse correlation between O2
and pCO2 will give additional quality control and the possibilities to study on-going
processes.
4. If possible, take reference water samples in the proximity of the sensors during at
least two occasions during the deployment to be analysed for DIC and Alkalinity and
calculate pCO2 (with CO2 sys).
5. Use CO2 optode specific Excel sheet, provided with the sensor, that contains the
equations to convert sensor raw data (Cal Phase) to pCO2 values taking into account
the sensors specific calibration coefficients. Please verify that the coefficients in the
sensor and in sheet are the same. The coefficients are available by connecting the
sensor to a PC (se manual).
6. Use adjustment coefficient in the Excel sheet to tune first set of reference data to
sensor readings.
7. Verify with reference readings at other occasions that the sensor has been stable
during the entire deployment.
8. If it is of interest to study and better understand the on-going processes in the studied
area pCO2 should be combined with another parameter in the carbonate system
(preferably Alkalinity) to obtain DIC (calculated using CO2 sys).
9. Changes in molar ratios between DIC and Oxygen can be compared and used to
quantify and understand the on-going processes. For more information about how
this can be done se Atamanchuk et al. (2015) Continuous long-term observations of
the carbonate system dynamics in the water column of a temperate fjord. Journal of
Marine Systems 148, 272–284.

The step-by-step procedure described above is targeted for pCO2 optodes. Several of these
steps should also be applicable to other pCO2 technologies including: Take reference water
samples at least two times during a deployment; Measure O2 and Salinity in parallel with
pCO2 ; Establish relation between Salinity and Alkalinity to be able to use measured Salinity
as a proxy for Alkalinity. Then use Alkalinity + pCO2 to calculate DIC; Use changes in molar
ratios of DIC and Oxygen to quantify and understand the on-going processes.

### 5.2.4 Data correction summary
The table below shows all correction methods usually applied in oceanography to adjust
physical and biogeochemical data obtained from autonomous sensors. These methods can
be used as Best Practices methods to correct bias observed in FixO3 data moorings.

Table 5.2.4 Summary of correction methods used nowadays for physical and biogeochemical parameters

Finally, pH and pCO2 data from recent sensors (CONTROS, Aanderaa, Seafet, ...) are
evoked but the quality control procedures are not ready to be proposed as best practices
yet. So far taking water samples and analysing those for DIC and Alkalinity, using certified
reference material, and calculating pH and pCO2 appears to be the most robust. A
calibration coefficients fitting seems to be the best way to correct the data for accuracy offset
and drift.