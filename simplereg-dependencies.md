# Installation Instructions of SimpleReg Dependencies

## Dependencies
Required tools and libraries:
* [NiftyReg][niftyreg]
* [FSL][fsl]
* [Convert3D][convert3d]
* [ITK_NiftyMIC][itkniftymic-install] (or (Wrap)ITK)

Optional tools and libraries are
* [ITK-SNAP][itksnap] (used for interactive visualization)

## Guidelines for installation

  * [NiftyReg][niftyreg-install]
  * [FSL][fsl-install]
  * [Convert3D-installer][convert3d-install] or [Convert3D-from-source][convert3d-source]
  * [ITK_NiftyMIC][itkniftymic-install]: The installation of ITK_NiftyMIC is recommended and certainly required in case of using [NiftyMIC][niftymic]. Otherwise `pip install itk` might be sufficient for most of the functionality of SimpleReg.
  * [ITK-SNAP][itksnap-install]

After installation, please make sure that 
* `reg_aladin`, `reg_f3d`
* `flirt`, `bet`
* `c3d_affine_tool`
* `itksnap`

can be called from the command line

[niftyreg]: https://cmiclab.cs.ucl.ac.uk/mmodat/niftyreg/wikis/home
[niftyreg-install]: https://cmiclab.cs.ucl.ac.uk/mmodat/niftyreg/wikis/install
[niftymic]: https://cmiclab.cs.ucl.ac.uk/GIFT-Surg/NiftyMIC/
[itkniftymic-install]: https://cmiclab.cs.ucl.ac.uk/GIFT-Surg/ITK_NiftyMIC/wikis/home
[fsl]: https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/
[fsl-install]: https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation
[convert3d]: http://www.itksnap.org/pmwiki/pmwiki.php?n=Convert3D.Convert3D
[convert3d-install]: http://www.itksnap.org/pmwiki/pmwiki.php?n=Downloads.C3D
[convert3d-source]: https://sourceforge.net/p/c3d/git/ci/master/tree/
[itksnap]: http://www.itksnap.org/pmwiki/pmwiki.php
[itksnap-install]: http://www.itksnap.org/pmwiki/pmwiki.php?n=Downloads.SNAP3