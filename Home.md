
The **isetlens toolbox** analyzes and visualizes ray trace calculations. It calculates key performance parameters of multicomponent lens systems, including field height and wavelength-dependent point spread functions, principal points and nodes, and the ABCD matrices for paraxial approximations.  Only analyses of spherical surfaces are implemented.

![Double Gauss - 4 points at different distances](https://github.com/isetcam/isetlens/wiki/images/dgaussLens.png)

The left image shows an example lens and a sample of rays traced from four points at different distances (not shown).  The right image shows the estimated point spread functions of the four points as an [isetcam](https://github.com/isetcam/isetcam/wiki) irradiance image (right).

## Calculations
The lens calculations are based on descriptions of spherical lenses with wavelength dependent indices of refraction; the same format used in [iset3d](https://github.com/isetcam/iset3d/wiki). The isetlens functions transform simple images into optical images (spectral irradiance). The calculations we perform include measurements of point spread functions, longitudinal and transverse chromatic aberration, autofocus, and ABCD matrices for light field calculations. Additional methods (spatial distortion, relative illumination, wavefront error) are planned.

## Data files
The data/lens directory contains a variety lens designs including standard, wide angle, and fish-eye lenses.  The lens data directory also includes representations of focal distance as a function of object distance for each lens.  

***

Implementation by Andy Lin, Michael Pieroni, and Brian Wandell


