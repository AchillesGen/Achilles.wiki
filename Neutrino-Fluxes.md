# Neutrino fluxes
## Flux files
Flux files should have the flux format specified in the first line. Current allowed formats are (numbers correspond to each column)

A. Achilles:
   1. Lower bin edge (MeV)
   2. Upper bin edge (MeV)
   3. Muon neutrino flux (nu/cm^2/POT/50 MeV)
   4. Absolute flux error (nu/cm^2/POT/50 MeV)

B. MiniBooNE:
   1. Lower bin edge (GeV)
   2. Upper bin edge (GeV)
   3-6. Flux of numu, numubar, nue, nuebar (nu/cm^2/POT/50 MeV)

A. T2K:
   1. Bin number
   2. Lower bin edge (GeV)
   3. Upper bin edge (GeV)
   4. Muon neutrino flux (nu/cm^2/50 MeV) // Fixme: per 1E12 POT?

## Flux handling
Fluxes files are read according to Spectrum::Spectrum in Beams.cc. Flux units can be specified in flux file by adding a 'units' line, for example
`units: v/cm^2/POT/50MeV`
Currently support for different units is limited.
Flux is integrated (`m_flux_integral`) and interpolated (`interp`) to build a probability distribution function which will be used as a weight (`Spectrum::GenerateWeight`) for efficient sampling.


