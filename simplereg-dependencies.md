# Installation Instructions of SimpleReg Dependencies

### Dependencies
Required tools and libraries:
* [NiftyReg][niftyreg] [tested version: 1.5.51]
* [FSL][fsl] [tested version: 5.0.10]
* [Convert3D][convert3d] [tested version: 1.0]
* [ITK_NiftyMIC][itkniftymic-install]

Recommended, but optional, tools and libraries are
* [ITK-SNAP][itksnap] (used for interactive visualization) [tested version: 3.6.0]

### Guidelines for installation

  * [NiftyReg][niftyreg-install]
  * [FSL][fsl-install]
  * [Convert3D-installer][convert3d-install] or [Convert3D-from-source][convert3d-source]
  * [ITK_NiftyMIC][itkniftymic-install]
  * [ITK-SNAP][itksnap-install]

After installation, please make sure that 
* `reg_aladin`, `reg_f3d`
* `flirt`, `bet`
* `c3d_affine_tool`

and, optionally,
* `itksnap`

can be called from the command line.

[niftyreg]: https://cmiclab.cs.ucl.ac.uk/mmodat/niftyreg/wikis/home
[niftyreg-install]: https://cmiclab.cs.ucl.ac.uk/mmodat/niftyreg/wikis/install
[niftymic]: https://github.com/gift-surg/NiftyMIC/
[itkniftymic-install]: https://github.com/gift-surg/ITK_NiftyMIC/wikis/home
[fsl]: https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/
[fsl-install]: https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation
[convert3d]: http://www.itksnap.org/pmwiki/pmwiki.php?n=Convert3D.Convert3D
[convert3d-install]: http://www.itksnap.org/pmwiki/pmwiki.php?n=Downloads.C3D
[convert3d-source]: https://sourceforge.net/p/c3d/git/ci/master/tree/
[itksnap]: http://www.itksnap.org/pmwiki/pmwiki.php
[itksnap-install]: http://www.itksnap.org/pmwiki/pmwiki.php?n=Downloads.SNAP3