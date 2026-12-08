
---
layout: project
title: Automobile Air-Conditioning System Redesign
description: Thermodynamic Analysis and Refrigerant Conversion from R-134a to R-1234yf
technologies:
  - Thermodynamic Analysis
  - Vapor-Compression Refrigeration
  - Refrigerant Property Tables
featured: true
---

## Project Overview

As part of MAE 2210 (Thermodynamics) at Cornell University, I analyzed the conversion of an automobile air-conditioning system from R-134a to R-1234yf.

The objective was to determine how changing the refrigerant would affect system performance and component requirements while maintaining the same cooling capacity and operating temperatures.

## Design Requirements

| Parameter | Specified Value |
|---|---|
| Cooling Capacity | 6.50 kW |
| Evaporator Temperature | 5°C |
| Condenser Temperature | 50°C |
| Compressor Isentropic Efficiency | 75% |
| Compressor Inlet Superheat | 0 K |
| Condenser Outlet Subcooling | 0 K |

## Engineering Analysis

Using refrigerant property tables, interpolation, and thermodynamic principles, I determined the operating conditions of the redesigned system and compared them with the original R-134a system.

The analysis included:

- Evaporator and condenser operating pressures.
- Thermodynamic properties at each state of the refrigeration cycle.
- Refrigerant mass flow rate and refrigeration effect.
- Compressor power and pressure ratio.
- Coefficient of performance (COP).
- Condenser heat rejection.
- Compressor inlet volumetric flow rate.
- Required changes in compressor displacement.

## Engineering Considerations

The project also examined how differences in refrigerant properties affect the design and performance of an air-conditioning system. In particular, I evaluated why changes to the compressor and expansion valve may be necessary even when the required cooling capacity remains unchanged.

## Complete Solution

The following document contains my detailed calculations, thermodynamic state analysis, performance comparison, and engineering discussion.

[View Complete Solution (PDF)]({{ "/assets/pdfs/thermodynamics-solution.pdf" | relative_url }})

<iframe
  src="{{ '/assets/pdfs/thermodynamics-solution.pdf' | relative_url }}"
  width="100%"
  height="850px"
  style="border: 1px solid #ccc; border-radius: 6px;">
</iframe>

<a href="{{ '/assets/pdfs/thermodynamics-solution.pdf' | relative_url }}" download>
  Download Solution PDF
</a>
