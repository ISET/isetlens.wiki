
The **isetlens toolbox**  helps us analyze lenses and visualize ray trace calculations.  We calculate fundamental quantities of the multicomponent system including point spread functions, principal points and nodes, and the ABCD matrices for the paraxial approximations.

![Double Gauss - 4 points at different distances](https://github.com/isetcam/isetlens/wiki/images/dgaussLens.png)

This image shows the lens and a sample of the rays (left) as well as the pointspread function (right) for four points at different distances from the lens.  The different distances produce different amounts of defocus.

## Calculations
The repository performs simple lens calculations based on description files used in [iset3d](https://github.com/isetcam/iset3d/wiki).  In addition, the functions transform these simple images into isetcam optical images to demonstrate various effects.  Amongst the simple calculations are measurements of point spread functions, longitudinal and transverse chromatic aberration, autofocus, and ABCD matrices for light field calculations. Additional methods are planned.

## Data files
The data/lens directory contains a variety lens designs including standard, wide angle, and fish-eye lenses.  The lens data directory also includes representations of focal distance as a function of object distance for each lens.  

Implementation by Andy Lin, Michael Pieroni, and Brian Wandell


