The Classical PSHA involves integrating the probabilities of experiencing a particular level of a selected ground motion parameter due to the total seismicity expected to occur in a area surrounding a site of interest during a specified time span.

[[Notes | http://opengem.plansthis.com/7)]] 

* Assumptions

The calculator computes hazard curves following the approach of Field et al. 2003 (Field, E.H., T.H. Jordan, and C.A. Cornell (2003), OpenSHA: A Developing Community-Modeling Environment for Seismic Hazard Analysis, Seismological Research Letters, 74, no. 4, p. 406-419.).

* Design

The seismogenic source model, together with the time span, is used to compute the corresponding **Earthquake Rupture Forecast (ERF)** (that is the list of all possible ruptures derived by the source model together with their probability of occurrence). The ERF is then used for the hazard curve calculation.

* User stories:

* Suggested Implementation


Back to [[Blue prints|BluePrints]]