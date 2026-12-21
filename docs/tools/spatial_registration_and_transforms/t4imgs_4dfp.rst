.. _t4imgs_4dfp:

Transform and Combine Multiple 4dfp Images
==========================================
.. rubric:: Tool: ``t4imgs_4dfp``

Synopsis
--------

::

   t4imgs_4dfp <inlist> <outfile> [-B] [-N] [-n] [-R] [-s] [-z] [-O<outspace>] [-@<endian>]

Description
-----------

Resamples and combines multiple 3D or 4D images listed in a plain-text list file (``<inlist>``) into a single output :ref:`4dfp image<image_data>` (``<outfile>``) by applying their respective :term:`t4file`.

``t4imgs_4dfp`` processes the input list sequentially and pairs each image with its own :term:`t4file` to process each image independently onto the shared target grid (frame-by-frame for 4D inputs). 
As each image is interpolated, its values are then multiplied by its corresponding weight (and any intensity scaling factor), summed into a per-voxel accumulated intensity, and then normalized into the output image.

If you would like to resample each image into its own ``<outfile>``, please use :ref:`t4img_4dfp<t4img_4dfp>`.

.. tip::
   Output spaces (``-O<outspace>``) and spatial interpolation methods (trilinear ``default``, cubic spline ``-s``, nearest-neighbor ``-n``) work the same way as in :ref:`t4img_4dfp<t4img_4dfp>`; see :ref:`t4img_outspace` and :ref:`t4img_interpolation` for more guidance.

.. rubric:: Key Capabilities

- **Group Templates & Multi-Scan Averaging**: The ``<inlist>`` list of inputs allows users to build study-specific templates across participants or average repeated acquisitions from the same session in a single pass.
- **Weighted & Coverage-Aware Averaging**: ``weight=`` is a custom value that sets how much each image contributes to the output while normalizing overlapping voxels from valid images.
- **Pre-Interpolation Masking & End-Slice Trimming**: Prior to resampling, ``mask=`` excludes non-brain tissue while ``slices=`` omits corrupted end-slices. Currently unavailable in :ref:`t4img_4dfp<t4img_4dfp>`.

.. warning::
   Because ``t4imgs_4dfp`` performs voxel-wise intensity averaging across inputs, all files in ``<inlist>`` should share the same image contrast and modality (T1w with T1w, or Z-maps with Z-maps).

.. _t4imgs_inlist:

.. rubric:: Input List Format (``<inlist>``)

``<inlist>`` is a plain-text file with one input scan per line. Each line starts with an image root name followed by optional space-separated ``var=value`` tokens (blank lines and ``#`` comments are ignored):

.. code-block:: text

   # Syntax:
   # <imgfile> [t4=<t4file>] [mask=<mskfile>] [scale=<float>] [weight=<float>] [slices=<low>to<high>]

   sub01_run1_zmap  t4=run1_to_711-2B_t4  mask=run1_mask  weight=1.0  slices=2to34
   sub01_run2_zmap  t4=run2_to_711-2B_t4  mask=run2_mask  weight=1.0  slices=2to34

``<imgfile>`` *(or ``img=<imgfile>``)*
   Input :ref:`4dfp image<image_data>` root name (extensions optional).

``t4=<t4file>``
   :term:`t4file` to be applied to this image. Defaults to an identity transform matrix if omitted.

``mask=<mskfile>``
   Native-space mask matching ``<imgfile>``'s grid. Voxels where ``mask <= 0.0`` are excluded prior to resampling.

``scale=<float>``
   Multiplies all voxel intensities in this image by a constant factor (defaults to ``1.0``). This value is also multiplied with any intensity scale factor from the ``t4file`` (unless ``-n`` is used).

``weight=<float>``
   Relative weight (or contribution) of this image in the weighted average (defaults to ``1.0``).

``slices=<low>to<high>``
   Keeps only slices ``<low>`` through ``<high>`` (``slices=3to28``) and excludes outer slices prior to resampling.

.. rubric:: How to Use Scaling and Weighting

**Scale:** Session-to-session differences in scanner gain or coil loading can shift global image brightness. Setting ``scale=`` normalizes each scan's intensity prior to averaging so brighter acquisitions do not disproportionately dominate the output. 

**Weight:** Rather than discarding scans affected by subtle head motion or lower signal quality, ``weight=`` adjusts each image's relative contribution to the combined sum. Weights can be calculated from objective quality metrics such as signal-to-noise ratio, :term:`eta Alignment Score`, or framewise motion/artifact ratings.

Usage
-----

.. list-table::
   :widths: 20 60
   :header-rows: 1

   - - Flag / Option
     - Description
   - - ``-B``
     - :bdg-warning:`Legacy` Converts input transformation matrices from legacy atlas :ref:`711-2A <atlas_711-2a>` to :ref:`711-2B <atlas_711-2b>`.
   - - ``-N``
     - Assigns ``NaN`` instead of ``0.0`` to output voxels with no valid input (out-of-FOV or masked).
   - - ``-n``
     - Uses :term:`Nearest-Neighbor Interpolation` (ignores intensity scaling within the :term:`t4file`).
   - - ``-R``
     - Suppresses creation of the :ref:`rec_file`.
   - - ``-s``
     - Enables :term:`Cubic Spline Interpolation`.
   - - ``-z``
     - Combines input images using :term:`Stouffer's Method`. See Case 3 in :ref:`t4imgs_examples`.
   - - ``-O<outspace>``
     - Sets the output space and voxel grid (defaults to ``333.0``; see :ref:`t4img_outspace`):

         - **711-2B shortcuts only** (``111``, ``222``, ``333[.n]``): Built-in resolution presets exclusively for :ref:`711-2B <atlas_711-2b>` space.
         - **Reference image** (``<image>``): Root name of an existing :term:`4dfp` volume whose grid and orientation to match; required for :ref:`MNI152 <atlas_mni>`, native, or custom spaces.
   - - ``-@<endian>``
     - Forces output binary format to :term:`Big-Endian` (``-@b``) or :term:`Little-Endian` (``-@l``); defaults to computer's endianness.

.. _t4imgs_examples:

Examples
--------

.. dropdown:: 💡 Click to show/hide usage examples
   :animate: fade-in

   .. tab-set::

      .. tab-item:: 🧠 Case 1: Multi-Scan Anatomical Average

         In this example, we are averaging all of this participant's MPRAGE (T1w) images to create a single averaged anatomical image in MNI152 space. The MSC dataset includes 4 T1w images from each participant across 2 structural sessions [1]_. We want to average them all together to boost the signal-to-noise ratio for our processing.
        
         When resampling multiple high-resolution images, we will make our first attempt using :term:`Trilinear Interpolation`. Using this method we will favor a safer, no-ringing interpolation over potentially sharper edges.

         Each session is paired with its corresponding MNI152 :term:`t4file` and ``-O<outspace>`` is set to ``MNI152_T1_1mm`` in order to ensure that all of our images are resampled onto a MNI 152 1mm grid.

         .. card:: 📥 Input Data
            :class-card: sd-bg-light sd-border-1 mb-3

            .. div:: card-help-top-right

               :card-help:`t4files were calculated using mpr2atl1_4dfp.`

            ``mpr_inlist``

            .. code-block:: text

               MSC01_ses01_run01_T1w t4=MSC01_ses01_run01_T1w_to_MNI152_T1_t4
               MSC01_ses01_run02_T1w t4=MSC01_ses01_run02_T1w_to_MNI152_T1_t4
               MSC01_ses02_run01_T1w t4=MSC01_ses02_run01_T1w_to_MNI152_T1_t4
               MSC01_ses02_run02_T1w t4=MSC01_ses02_run02_T1w_to_MNI152_T1_t4

         **1. Execute Command:**

         .. code-block:: bash

            t4imgs_4dfp mpr_inlist MSC01_combined_mpr -O$REFDIR/MNI152/MNI152_T1_1mm

         **2. Output:**

         .. grid:: 1 2 2 2
                :gutter: 2

                .. grid-item-card:: 💻 Terminal

                  .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/case1/cmd1/t4imgs_c1_cmd1_terminal.png
                     :alt: Terminal output
                     :align: center

                .. grid-item-card:: 📄 IFH

                  .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/case1/cmd1/t4imgs_c1_cmd1_ifh.png
                     :alt: ifh
                     :align: center

         **3. Visualization:**

         .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/case1/cmd1/t4imgs_c1_cmd1_output.png
            :alt: Comparison
            :align: center
            :width: 80%

      .. tab-item:: 📈 Case 2: Weighted Average MPRAGE With Spline

         In this example, we are building on case 1 and making some small adjustments to see if we can get a more fitting averaged MPRAGE. 
         The changes from case 1 to case 2 attempt to sharpen the edges with cubic spline interpolation (``-s``), normalize scanner brightness (``scale=``), and reduce/increase specific image contribution (``weight=``). 

         .. tip::
            Determining whether to use spline or trilinear interpolation is difficult at a glance. Running both interpolation methods and overlaying them will help showcase which is better for your data.

         .. card:: 📥 Input Data
            :class-card: sd-bg-light sd-border-1 mb-3

            .. div:: card-help-top-right

               :card-help:`The weight and scale values in this example are arbitrarily assigned to showcase their functionality. | | t4files were calculated using mpr2atl1_4dfp.`

            Define the input runs, transforms, and per-run ``weight`` and ``scale`` factors in a plain-text list file (``mpr_inlist_with_weight_and_scale``):

            .. code-block:: text

               MSC01_ses01_run01_T1w t4=MSC01_ses01_run01_T1w_to_MNI152_T1_t4 weight=1.12 scale=0.98
               MSC01_ses01_run02_T1w t4=MSC01_ses01_run02_T1w_to_MNI152_T1_t4 weight=1.10 scale=1.02
               MSC01_ses02_run01_T1w t4=MSC01_ses02_run01_T1w_to_MNI152_T1_t4 weight=1.06 scale=0.75
               MSC01_ses02_run02_T1w t4=MSC01_ses02_run02_T1w_to_MNI152_T1_t4 weight=0.50 scale=1.04

         **1. Execute Command:**

         .. code-block:: bash

            t4imgs_4dfp mpr_inlist_with_weight_and_scale MSC01_combined_mpr_with_weight_and_scale -O$REFDIR/MNI152/MNI152_T1_1mm -s -N

         **2. Output:**

         .. grid:: 1 2 2 2
                :gutter: 2

                .. grid-item-card:: 💻 Terminal

                  .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/case2/cmd1/t4imgs_c2_cmd1_terminal.png
                     :alt: Terminal output
                     :align: center

                .. grid-item-card:: 📄 IFH

                  .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/case2/cmd1/t4imgs_c2_cmd1_ifh.png
                     :alt: ifh
                     :align: center

         **3. Visualization:**

         .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/case2/cmd1/t4imgs_c2_cmd1_output.png
            :alt: Comparison
            :align: center
            :width: 80%

      .. tab-item:: 📊 Case 3: Combining Functional Connectivity Maps (-z)

         In this example, we combine functional connectivity maps from all 10 sessions of the same participant to boost statistical power across repeated scans.

         When combining repeated scans from the same participant, simply averaging connectivity maps (dividing by :math:`N`) keeps peak values flat instead of reflecting the greater statistical confidence gained from collecting 10 sessions. We enable ``-z`` to apply :term:`Stouffer's Method`, dividing by :math:`\sqrt{N}` instead of :math:`N` so the combined values scale with the extra data.

         .. card:: 📥 Input Data
            :class-card: sd-bg-light sd-border-1 mb-3

            ``zfrm_inlist``; Because these connectivity maps are already in MNI152 space, ``t4=`` is omitted (defaulting to an identity transform).

            .. code-block:: text

               MSC01_ses01/FCmaps/MSC01_ses01_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses02/FCmaps/MSC01_ses02_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses03/FCmaps/MSC01_ses03_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses04/FCmaps/MSC01_ses04_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses05/FCmaps/MSC01_ses05_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses06/FCmaps/MSC01_ses06_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses07/FCmaps/MSC01_ses07_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses08/FCmaps/MSC01_ses08_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses09/FCmaps/MSC01_ses09_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses10/FCmaps/MSC01_ses10_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img

         **1. Execute Command:**

         We pass ``-O$REFDIR/MNI152/MNI152_T1_3mm`` to keep the images on a 3mm MNI152 grid while applying ``-z`` normalization:

         .. code-block:: bash

            t4imgs_4dfp zfrm_inlist -z -N -O$REFDIR/MNI152/MNI152_T1_3mm MSC01_stat_avg

         **2. Output:**

         .. grid:: 1 2 2 2
                :gutter: 2

                .. grid-item-card:: 💻 Terminal

                  .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/case3/cmd1/t4imgs_c3_cmd1_terminal.png
                     :alt: Terminal output
                     :align: center

                .. grid-item-card:: 📄 IFH

                  .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/case3/cmd1/t4imgs_c3_cmd1_ifh.png
                     :alt: ifh
                     :align: center

         **3. Visualization:**

         .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/case3/cmd1/t4imgs_c3_cmd1_output.png
            :alt: Comparison
            :align: center
            :width: 80%

      .. tab-item:: ⚠️ Common Errors
         :class-label: tab-error

         .. tab-set::

            .. tab-item:: ❌ Image Does Not Exist
               :class-label: tab-error

               **Cause:** Misspelling or referencing a file that does not exist.

               **Command Attempt:**

               .. code-block:: text

                  MSC01_ses01_run01_T1w2 t4=MSC01_ses01_run01_T1w_to_MNI152_T1_t4
                  MSC01_ses01_run02_T1w t4=MSC01_ses01_run02_T1w_to_MNI152_T1_t4
                  MSC01_ses02_run01_T1w t4=MSC01_ses02_run01_T1w_to_MNI152_T1_t4
                  MSC01_ses02_run02_T1w t4=MSC01_ses02_run02_T1w_to_MNI152_T1_t4

               .. code-block:: bash

                  t4imgs_4dfp mpr_inlist MSC01_combined_mpr -O$REFDIR/MNI152/MNI152_T1_1mm

               **Error Output:**

               .. code-block:: text

                  Getifh: MSC01_ses01_run01_T1w2.4dfp.ifh read error
                  get_4dfp_dimoe_quiet: MSC01_ses01_run01_T1w2 read error

               .. admonition:: Resolution
                  :class: warning

                  Always make sure you are referencing files that exist in the directory you are pointing to.

            .. tab-item:: ❌ Mask Dimension Mismatch
               :class-label: tab-error

               **Cause:** Specifying a ``mask=<mskfile>`` in ``<inlist>`` whose matrix dimensions, voxel sizes, or anatomical orientation do not match the corresponding input ``<imgfile>``.

               **Command Attempt:**

               .. code-block:: text

                  MSC01_ses01_run01_T1w t4=MSC01_ses01_run01_T1w_to_MNI152_T1_t4 mask=MSC01_ses01_run01_mpr_brain_mask
                  MSC01_ses01_run02_T1w t4=MSC01_ses01_run02_T1w_to_MNI152_T1_t4
                  MSC01_ses02_run01_T1w t4=MSC01_ses02_run01_T1w_to_MNI152_T1_t4
                  MSC01_ses02_run02_T1w t4=MSC01_ses02_run02_T1w_to_MNI152_T1_t4

               .. code-block:: bash

                  t4imgs_4dfp mpr_inlist MSC01_combined_mpr -O$REFDIR/MNI152/MNI152_T1_1mm

               **Error Output:**

               .. code-block:: text

                  t4imgs_4dfp: MSC01_ses01_run01_mpr_brain_mask.4dfp.img MSC01_ses01_run01_T1w.4dfp.img dimension mismatch

               .. admonition:: Resolution
                  :class: warning

                  Make sure every ``mask=`` file in ``<inlist>`` is in the **same native space and grid** as its respective ``<imgfile>``.

            .. tab-item:: ❌ Spaces Around ``=`` in List (Silent Failure)
               :class-label: tab-error

               **Cause:** Inserting spaces around ``=`` in ``<inlist>`` options.

               **Command Attempt:**

               .. code-block:: text

                  MSC01_ses01_run01_T1w t4=MSC01_ses01_run01_T1w_to_MNI152_T1_t4 weight = 1.12 scale=0.98
                  MSC01_ses01_run02_T1w t4=MSC01_ses01_run02_T1w_to_MNI152_T1_t4 weight=1.10 scale=1.02
                  MSC01_ses02_run01_T1w t4=MSC01_ses02_run01_T1w_to_MNI152_T1_t4 weight=1.06 scale=0.75
                  MSC01_ses02_run02_T1w t4=MSC01_ses02_run02_T1w_to_MNI152_T1_t4 weight=0.50 scale=1.04
               
               .. code-block:: bash

                  t4imgs_4dfp mpr_inlist_with_weight_and_scale MSC01_combined_mpr_with_weight_and_scale -O$REFDIR/MNI152/MNI152_T1_1mm -s -N

               **Observed Behavior:**

               With a space between ``weight`` and ``1.12``, ``t4imgs_4dfp`` will skip that parameter as if it does not exist.

               .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/errors/space_in_equal/t4imgs_error_space_in_equal.png
                  :alt: terminal
                  :align: center

               .. admonition:: Resolution
                  :class: warning

                  Always make sure there are no spaces within the ``var=value`` pairs.

References
----------

.. [1] Gordon, E. M., Laumann, T. O., Gilmore, A. W., Newbold, D. J., Greene, D. J., Berg, J. J., Ortega, M., Hoyt-Drazen, C., Gratton, C., Sun, H., Hampton, J. M., Coalson, R. S., Nguyen, A. L., McDermott, K. B., Shimony, J. S., Snyder, A. Z., Schlaggar, B. L., Petersen, S. E., Nelson, S. M., & Dosenbach, N. U. F. (2017). Precision Functional Mapping of Individual Human Brains. *Neuron*, 95(4), 791–807.e7. `https://pmc.ncbi.nlm.nih.gov/articles/PMC5576360/ <https://pmc.ncbi.nlm.nih.gov/articles/PMC5576360/>`_