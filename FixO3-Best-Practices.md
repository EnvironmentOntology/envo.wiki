# Preamble
The Fixed point Open Ocean Observatory network (FixO3) seeks to integrate European open ocean fixed point observatories and to improve access to these key installations for the broader community. This handbook collects the “best practices” in all phases of the system covering the entire infrastructural chain of data acquisition. It includes recommendations on how to produce high quality data aiming towards common methodologies and protocols within the FixO3 network. Find out more Web: www.fixO3.eu Twitter: @fixO3Project FixO3 is a project financed by the European Commission through the 7th Framework Programme for Research, Grant Agreement 312463 Handbook

This wiki page extracts sections of the FixO3 handbook which collects the “best practices” in all phases of the system covering the entire infrastructural chain of data acquisition.
Find out more Web: www.fixO3.eu Twitter: @fixO3Project FixO3 is a project financed by the European Commission through the 7th Framework Programme for Research, Grant Agreement 312463

# 5: Quality control procedures and data correction
## 5.2: Data correction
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

