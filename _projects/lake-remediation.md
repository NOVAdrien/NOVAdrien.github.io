---
layout: entry
title: "Lake remediation with a bioreactor"
description: Modelling and optimising the clean-up of a polluted lake.
importance: 9
category: other
img: assets/img/projects/lake-remediation.png
caption: "From our report: pollutant concentration in the lake over time, with a variable flow rate (blue) and the best constant one (orange)."
stack: [Python, SciPy, ODEs]
facts:
  - [When, "April to May 2025"]
  - [Where, "Polytech Sorbonne"]
  - [Course, "Scientific computing"]
  - [Team, "Kareem Abi Kaedbey, Roger Daccache, Alexis Duch and me"]
  - [Supervisor, "Myriam Comte"]
links:
  - ["Code and report on GitHub", https://github.com/NOVAdrien/Modelisation-de-depollution-d-un-lac-avec-un-bioreacteur]
---

**Problem.** A lake can be cleaned by pumping its water through a small bioreactor, where biomass feeds on the pollutant. How fast should the pump run to finish as early as possible?

**What we did**

- Modelled the biomass and the pollutant in the lake and the bioreactor with nonlinear ordinary differential equations.
- Studied the stability of the equilibria with the eigenvalues of the Jacobian.
- Compared the explicit Euler, implicit Euler and fourth-order Runge-Kutta methods.
- Optimised the pumping flow rate with SciPy.

**Result.** In simulation, a flow rate that changes in steps cleans the lake faster than the best constant flow rate.
