.. _atlases:

Atlases
=======

.. _atlas_talairach:

Talairach Space (1988)
----------------------

Defined by the 1988 Talairach and Tournoux atlas [1]_, this coordinate system establishes the anatomical conventions underlying 4dfp's native atlas space, placing the origin :math:`(0, 0, 0)` at the anterior commissure (AC) along the horizontal AC-PC line. 
4dfp aligns images to volumetric MRI templates that are pre-scaled to match 1988 Talairach brain proportions [1]_ [2]_ [3]_.

.. _atlas_711-2b:

711-2B
------

**711-2B** is 4dfp's native reference space, built from an average of 12 young-adult T1-weighted MRI scans aligned to 1988 Talairach proportions [2]_ [3]_. 
Core 4dfp tools often provide shortcut options for ``711-2B`` to make using that atlas space easier. The three main ``711-2B`` grids are:

- **111** (1 mm isotropic, :math:`176 \times 208 \times 176` voxels)
- **222** (2 mm isotropic, :math:`128 \times 128 \times 75` voxels)
- **333** (3 mm isotropic, :math:`48 \times 64 \times 48` voxels)

.. _atlas_711-2a:

711-2A (Legacy)
---------------

**711-2A** is an earlier iteration of :ref:`711-2B<atlas_711-2b>`. 4dfp tools sometimes include exact conversion transform between the two spaces so legacy ``711-2A`` data can be resampled onto standard ``711-2B`` grids.

.. _atlas_mni:

MNI152
------

Developed at the Montreal Neurological Institute (MNI) and through the International Consortium for Brain Mapping (ICBM) [4]_, **MNI152** is a standard population-averaged space used as a final output target in most modern preprocessing pipelines. 
Although a lot of modern pipelines will register the images directly to MNI space, there are pre-made :term:`t4files <t4file>` that can convert between ``711-2B`` and ``MNI152``..

.. rubric:: References

.. rubric:: References

.. [1] Talairach, J., & Tournoux, P. (1988). *Co-Planar Stereotaxic Atlas of the Human Brain: 3-Dimensional Proportional System: An Approach to Cerebral Imaging*. Thieme Medical Publishers.

.. [2] Ojemann, J. G., Akbudak, E., Snyder, A. Z., McKinstry, R. C., Raichle, M. E., & Conturo, T. E. (1997). `Anatomic Localization and Quantitative Analysis of Gradient-Refocused Echo-Planar fMRI Susceptibility Artifacts <https://doi.org/10.1006/nimg.1997.0289>`_. *NeuroImage*, 6(3), 156–167.

.. [3] Buckner, R. L., Head, D., Parker, J., Fotenos, A. F., Marcus, D., Morris, J. C., & Snyder, A. Z. (2004). `A unified approach for morphometric and functional data analysis in young, old, and demented adults using automated atlas-based head size normalization: reliability and validation against manual measurement of total intracranial volume <https://doi.org/10.1016/j.neuroimage.2004.06.018>`_. *NeuroImage*, 23(2), 724–738.

.. [4] Mazziotta, J., Toga, A., Evans, A., Fox, P., Lancaster, J., et al. (2001). `A probabilistic atlas and reference system for the human brain: International Consortium for Brain Mapping (ICBM) <https://doi.org/10.1098/rstb.2001.0915>`_. *Philosophical Transactions of the Royal Society of London. Series B: Biological Sciences*, 356(1412), 1293–1322.