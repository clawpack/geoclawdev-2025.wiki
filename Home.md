Welcome to the geoclawdev-2025 wiki!

## Possible topics for the hackathon:

 - Add sediment transport to D-Claw (and GeoClaw?)
 - Add precipitation as a standard feature in GeoClaw and D-Claw
 - PyVista/GeoVista visualization tools in 3D
 - Add more examples to geoclaw/examples, e.g. 
    - periodic in longitude on sphere
    - illustrating restart capabilities

## General housekeeping things we could tackle:
 - Fix regression testing using pytest, add more regression tests
 - Are flagregions checked based on cell centers or edges?  (Causes problems in regression testing)
 - Test if GeoClaw works with more than 2 ghost cells?
 - Think about ways to make `num_eqn` aka `nvar` aka `meqn` a constant value instead of variable using iso-c bindings. Test if this speeds up the code.
 - Speed up limiters using a "merge" command.
