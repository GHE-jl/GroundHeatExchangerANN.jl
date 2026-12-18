# GroundHeatExchangerANN.jl

[![CI](https://github.com/GHE-jl/GroundHeatExchangerANN.jl/actions/workflows/CI.yml/badge.svg)](https://github.com/GHE-jl/GroundHeatExchangerANN.jl/actions/workflows/CI.yml)
[![Docs](https://img.shields.io/badge/docs-blue.svg)](https://GHE-jl.github.io/GroundHeatExchangerANN.jl/)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)

Julia package for the short-term g-function of the borehole-outlet fluid temperature of a
single U-tube ground heat exchanger, from trained artificial neural networks (ANNs). The networks
emulate the thermal resistance and capacity model and yield the dimensionless outlet
g-function for a 1 °C step between the borehole inlet and outlet, including the borehole geometry,
thermal capacity and vertical fluid advection. Two networks are available: `PublishedANN`
(Pasquier, Zarrella & Labib, 2018; 7 days) and `DeepANN` (Pasquier & Marcotte, 2020; 21 days,
pipe properties free and wider validity ranges).

The package is part of the GHE.jl ecosystem: its networks are re-exported by
[GroundHeatExchanger.jl](https://github.com/GHE-jl/GroundHeatExchanger.jl), whose
`outlet_gfunction` joins them to a long-term ground model from minutes to decades.

## Installation

```julia
using Pkg
Pkg.add("GroundHeatExchangerANN")
```

## Example

```julia
using GroundHeatExchangerANN

rb, ri, ro, H, s, V̇ = 0.08, 0.017, 0.022, 150.0, 0.05, 30 / 6e4   # geometry [m], flow [m³/s]
ks, Cs, kg, Cg      = 3.0, 2.11e6, 1.6, 2.0e6                    # ground and grout
kp, Cp, Cf          = 0.4, 1.9e6, 4.2e6                          # pipe and fluid
t = exp10.(range(log10(60.0), log10(7 * 86400.0); length = 100))  # 1 min to 7 days
t, g = ann(DeepANN(), t, rb, ri, ro, H, s, V̇, ks, Cs, kg, Cg, kp, Cp, Cf)
```

## Documentation

The [documentation](https://GHE-jl.github.io/GroundHeatExchangerANN.jl/) has the two networks,
their validity ranges, the conventions and the API reference. The `script/` folder (own
environment, `julia --project=script script/<name>.jl`) reproduces its figures and numbers.
