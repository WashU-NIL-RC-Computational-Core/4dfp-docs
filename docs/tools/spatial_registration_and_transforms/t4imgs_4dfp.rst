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

Usage
-----

.. list-table::
   :widths: 20 60
   :header-rows: 1

   - - Flag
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
     - Divides accumulated voxel sums by the square root of the total weight (:math:`\sqrt{\sum w_i}`, or :math:`\sqrt{N}` for :math:`N` equally weighted scans) for combining inputs that are **already z-scored**.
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

         In this example, we are averaging all of this participant's MPRAGE (T1w) images to create a native space atlas. When resampling multiple high-resolution images, we can use :term:`Trilinear Interpolation` to resample and average multiple structural acquisitions directly into target space in a single pass.

         We set ``-O<outspace>`` to one of the participant's input images and align all of the subsequent images to that image in order to create the native space atlas.

         .. card:: 📥 Input Data
            :class-card: sd-bg-light sd-border-1 mb-3

            ``mpr_inlist``

            .. code-block:: text

               MSC01_ses01/MSC01_ses01_mpr t4=MSC01_ses02/MSC01_ses01_mpr_to_MSC01_ses01_mpr_t4
               MSC01_ses02/MSC01_ses02_mpr t4=MSC01_ses02/MSC01_ses02_mpr_to_MSC01_ses01_mpr_t4
               MSC01_ses03/MSC01_ses03_mpr t4=MSC01_ses03/MSC01_ses03_mpr_to_MSC01_ses01_mpr_t4
               MSC01_ses04/MSC01_ses04_mpr t4=MSC01_ses04/MSC01_ses04_mpr_to_MSC01_ses01_mpr_t4
               MSC01_ses05/MSC01_ses05_mpr t4=MSC01_ses05/MSC01_ses05_mpr_to_MSC01_ses01_mpr_t4
               MSC01_ses06/MSC01_ses06_mpr t4=MSC01_ses06/MSC01_ses06_mpr_to_MSC01_ses01_mpr_t4
               MSC01_ses07/MSC01_ses07_mpr t4=MSC01_ses07/MSC01_ses07_mpr_to_MSC01_ses01_mpr_t4
               MSC01_ses08/MSC01_ses08_mpr t4=MSC01_ses08/MSC01_ses08_mpr_to_MSC01_ses01_mpr_t4
               MSC01_ses09/MSC01_ses09_mpr t4=MSC01_ses09/MSC01_ses09_mpr_to_MSC01_ses01_mpr_t4
               MSC01_ses10/MSC01_ses10_mpr t4=MSC01_ses10/MSC01_ses10_mpr_to_MSC01_ses01_mpr_t4
               
         **1. Execute Command:**

         .. code-block:: bash

            t4imgs_4dfp mpr_inlist -OMSC01_ses01/MSC01_ses01_mpr MSC01_combined_mpr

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

         In this example, we are averaging all of this participant's MPRAGE (T1w) images to create a native space atlas, similar to case 1. This example seeks to control how much each input image contributes to the final average brain by using the ``weight=`` and ``scale=`` options in the ``<inlist>``. We are also utilizing the ``-s`` option to perform spline interpolation. 
        
         Since the resulting image is high resolution, it will be difficult to really see the difference between spline and trilinear interpolation. Running both interpolation methods and overlaying them may showcase the differences a little better, but trial and error will need to be exhibited to find the best option.

         Similar to case 1, we are aligning all of the images together and keeping them in native space.

         .. card:: 📥 Input Data
            :class-card: sd-bg-light sd-border-1 mb-3

            .. div:: card-help-top-right

               :card-help:`weight= scales both the sum and normalization denominator; scale= adjusts intensity amplitude only.`

            First, define the input runs, transforms, and per-run ``weight`` and ``scale`` factors in a plain-text list file (``mpr_inlist_with_weight_and_scale``):

            .. code-block:: text

               MSC01_ses01/MSC01_ses01_mpr t4=MSC01_ses02/MSC01_ses01_mpr_to_MSC01_ses01_mpr_t4 weight=1.12 scale=0.98
               MSC01_ses02/MSC01_ses02_mpr t4=MSC01_ses02/MSC01_ses02_mpr_to_MSC01_ses01_mpr_t4 weight=1.10 scale=1.02
               MSC01_ses03/MSC01_ses03_mpr t4=MSC01_ses03/MSC01_ses03_mpr_to_MSC01_ses01_mpr_t4 weight=1.06 scale=0.75
               MSC01_ses04/MSC01_ses04_mpr t4=MSC01_ses04/MSC01_ses04_mpr_to_MSC01_ses01_mpr_t4 weight=0.75 scale=1.02
               MSC01_ses05/MSC01_ses05_mpr t4=MSC01_ses05/MSC01_ses05_mpr_to_MSC01_ses01_mpr_t4 weight=0.50 scale=1.04
               MSC01_ses06/MSC01_ses06_mpr t4=MSC01_ses06/MSC01_ses06_mpr_to_MSC01_ses01_mpr_t4 weight=0.85 scale=1.00
               MSC01_ses07/MSC01_ses07_mpr t4=MSC01_ses07/MSC01_ses07_mpr_to_MSC01_ses01_mpr_t4 weight=1.20 scale=0.96
               MSC01_ses08/MSC01_ses08_mpr t4=MSC01_ses08/MSC01_ses08_mpr_to_MSC01_ses01_mpr_t4 weight=1.15 scale=0.97
               MSC01_ses09/MSC01_ses09_mpr t4=MSC01_ses09/MSC01_ses09_mpr_to_MSC01_ses01_mpr_t4 weight=1.03 scale=0.93
               MSC01_ses10/MSC01_ses10_mpr t4=MSC01_ses10/MSC01_ses10_mpr_to_MSC01_ses01_mpr_t4 weight=0.90 scale=0.92
         
         **1. Execute Command:**

         .. code-block:: bash

            t4imgs_4dfp mpr_inlist_with_weight_and_scale -OMSC01_ses01/MSC01_ses01_mpr MSC01_combined_mpr_with_weight_and_scale -s -N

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

      .. tab-item:: 📊 Case 3: Combining Functional Z-Maps (-z)

         We use the ``-z`` option on images that are already statistical Z-scores. You can identify these images with ``zfrm`` in the filename or ``rho2z_4dfp`` in the :ref:`rec_file`.

         .. card:: 📥 Input Data
            :class-card: sd-bg-light sd-border-1 mb-3

            ``zscore_inlist``

            .. code-block:: text

               MSC01_ses01/FCmaps/MSC01_ses01_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses02/FCmaps/MSC01_ses02_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img
               MSC01_ses03/FCmaps/MSC01_ses03_faln_dbnd_xr3d_uwrp_on_nl_MNI152_T1_3mm_bpss_resid_b30_tcorr_dfnd_zfrm.4dfp.img

         **1. Execute Command:**

         Pass ``-z`` so voxel sums are divided by :math:`\sqrt{\sum w_i}` instead of :math:`\sum w_i`:

         .. code-block:: bash

            t4imgs_4dfp zscore_inlist -z -N -O$REFDIR/MNI152/MNI152_T1_2mm MSC01_combined_zmap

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

         .. div:: card-help-top-right

            :card-help:`Masked using maskimg_4dfp for better visualization.`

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

                  MSC01_ses01/MSC01_ses01_mpr2 t4=MSC01_ses02/MSC01_ses01_mpr_to_MSC01_ses01_mpr_t4
                  MSC01_ses02/MSC01_ses02_mpr t4=MSC01_ses02/MSC01_ses02_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses03/MSC01_ses03_mpr t4=MSC01_ses03/MSC01_ses03_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses04/MSC01_ses04_mpr t4=MSC01_ses04/MSC01_ses04_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses05/MSC01_ses05_mpr t4=MSC01_ses05/MSC01_ses05_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses06/MSC01_ses06_mpr t4=MSC01_ses06/MSC01_ses06_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses07/MSC01_ses07_mpr t4=MSC01_ses07/MSC01_ses07_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses08/MSC01_ses08_mpr t4=MSC01_ses08/MSC01_ses08_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses09/MSC01_ses09_mpr t4=MSC01_ses09/MSC01_ses09_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses10/MSC01_ses10_mpr t4=MSC01_ses10/MSC01_ses10_mpr_to_MSC01_ses01_mpr_t4 

               .. code-block:: bash

                  t4imgs_4dfp -O111 mpr_inlist MSC01_mpr_avg_111

               **Error Output:**

               .. code-block:: text

                  Getifh: MSC01_ses01/MSC01_ses01_mpr2.4dfp.ifh read error
                  get_4dfp_dimoe_quiet: MSC01_ses01/MSC01_ses01_mpr2 read error

               .. admonition:: Resolution
                  :class: warning

                  Always make sure you are referencing files that exist in the directory you are pointing to.

            .. tab-item:: ❌ Mask Dimension Mismatch
               :class-label: tab-error

               **Cause:** Specifying a ``mask=<mskfile>`` in ``<inlist>`` whose matrix dimensions, voxel sizes, or anatomical orientation do not match the corresponding input ``<imgfile>``.

               **Command Attempt:**

               .. code-block:: text

                  MSC01_ses01/MSC01_ses01_mpr t4=MSC01_ses02/MSC01_ses01_mpr_to_MSC01_ses01_mpr_t4 mask=MSC01_ses01_mpr_brain_mask
                  MSC01_ses02/MSC01_ses02_mpr t4=MSC01_ses02/MSC01_ses02_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses03/MSC01_ses03_mpr t4=MSC01_ses03/MSC01_ses03_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses04/MSC01_ses04_mpr t4=MSC01_ses04/MSC01_ses04_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses05/MSC01_ses05_mpr t4=MSC01_ses05/MSC01_ses05_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses06/MSC01_ses06_mpr t4=MSC01_ses06/MSC01_ses06_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses07/MSC01_ses07_mpr t4=MSC01_ses07/MSC01_ses07_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses08/MSC01_ses08_mpr t4=MSC01_ses08/MSC01_ses08_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses09/MSC01_ses09_mpr t4=MSC01_ses09/MSC01_ses09_mpr_to_MSC01_ses01_mpr_t4 
                  MSC01_ses10/MSC01_ses10_mpr t4=MSC01_ses10/MSC01_ses10_mpr_to_MSC01_ses01_mpr_t4 

               .. code-block:: bash

                  t4imgs_4dfp -O111 mpr_inlist MSC01_mpr_avg_111

               **Error Output:**

               .. code-block:: text

                  t4imgs_4dfp: MSC01_ses01/MSC01_ses01_mpr_brain_mask.4dfp.img MSC01_ses01/MSC01_ses01_mpr.4dfp.img dimension mismatch

               .. admonition:: Resolution
                  :class: warning

                  Make sure every ``mask=`` file in ``<inlist>`` is in the **same native space and grid** as its respective ``<imgfile>``.

            .. tab-item:: ❌ Spaces Around ``=`` in List (Silent Failure)
               :class-label: tab-error

               **Cause:** Inserting spaces around ``=`` in ``<inlist>`` options.

               **Command Attempt:**


               .. code-block:: text

                  MSC01_ses01/MSC01_ses01_mpr t4=MSC01_ses01/MSC01_ses01_mpr_to_711-2B_111_t4  weight = 0.5 scale=1.0
               
               .. code-block:: bash

                  t4imgs_4dfp mpr_inlist_with_weight_and_scale MSC01_mpr_avg_111 -O111

               **Observed Behavior:**

               With a space between ``weight`` and ``0.5``, ``t4imgs_4dfp`` will skip that parameter as if it does not exist.

               .. image:: /_static/tools/spatial_registration_and_transforms/t4imgs_4dfp/errors/space_in_equal/t4imgs_error_space_in_equal.png
                  :alt: terminal
                  :align: center

               .. admonition:: Resolution
                  :class: warning

                  Always make sure there are no spaces within the ``var=value`` pairs.