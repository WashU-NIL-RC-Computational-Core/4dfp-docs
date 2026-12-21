.. _t4_inv:

Invert 4dfp Transform
=====================
.. rubric:: Tool: ``t4_inv``

Synopsis
--------

::

   t4_inv <t4file> [<inv_t4file>] [-u]

Description
-----------

Computes the matrix inverse (:math:`T^{-1}`) of a :math:`4 \times 4` spatial transformation matrix (:term:`t4file`), reversing the mapping direction between source and target coordinate spaces. For example, inverting ``A_to_B_t4`` produces ``B_to_A_t4``.

If the input :term:`t4file` includes a multiplicative intensity ``scale:`` parameter, ``t4_inv`` also computes its reciprocal (:math:`1 / \text{scale}`) unless suppressed with ``-u``.

If ``<inv_t4file>`` is omitted, ``t4_inv`` automatically constructs the output filename in the current working directory by swapping the source and target names around ``_to_`` (e.g., ``scanA_to_scanB_t4`` becomes ``scanB_to_scanA_t4``).

Usage
-----

.. list-table::
   :widths: 20 60
   :header-rows: 1

   - - Flag / Argument
     - Description
   - - ``-u``
     - Suppresses the multiplicative intensity ``scale:`` field in the output :term:`t4file` (even if the input transform contains a non-zero scale factor).

.. note::
   * **Automatic Output Naming:** When ``<inv_t4file>`` is omitted, ``t4_inv`` strips any leading directory path from ``<t4file>`` and parses the basename for the pattern ``<source>_to_<target>_t4`` to write ``<target>_to_<source>_t4`` in the **current working directory**.
   * **Non-Standard Filenames:** If ``<t4file>`` does not contain both ``_to_`` and ``_t4`` (for example, ``custom_matrix.t4``), ``<inv_t4file>`` **must** be specified explicitly; otherwise ``t4_inv`` exits immediately without writing output.

Transform & Scale Inversion
---------------------------

``t4_inv`` applies distinct inversion rules to the spatial matrix and intensity scaling components of a :term:`t4file`:

.. list-table::
   :widths: 22 78
   :header-rows: 1

   * - Component
     - Inversion Behavior
   * - **Spatial Matrix** (:math:`4 \times 4`)
     - Computes the full matrix inverse :math:`T^{-1}` of the homogeneous transformation matrix, inverting rotation, translation, scaling, and shear simultaneously.
   * - **Intensity Scale** (``scale:``)
     - If the input contains a non-zero ``scale:`` value :math:`s`, writes ``scale:`` as :math:`1 / s` in the output file. If ``-u`` is passed or the input has no ``scale:`` entry, the ``scale:`` line is omitted from the output.

Examples
--------

.. dropdown:: 💡 Click to show/hide usage examples
   :animate: fade-in

   .. tab-set::

      .. tab-item:: 🔄 Case 1: Auto-Named Inverse Transform

         When an input transform follows the standard ``<source>_to_<target>_t4`` naming convention, you can omit ``<inv_t4file>`` and let ``t4_inv`` generate the reversed filename automatically.

         **1. Execute Command:**

         .. code-block:: bash

            t4_inv MSC01_ses01_anat_ave_to_MSC01_ses01_mpr_t4

         **2. Terminal Output:**

         ``t4_inv`` prints the input matrix and scale, computes the inverse, and writes ``MSC01_ses01_mpr_to_MSC01_ses01_anat_ave_t4`` in the current directory:

         .. code-block:: text

            $Id: t4_inv.c,v 1.2 2025/02/05 05:16:09 avi Exp $
            Reading: MSC01_ses01_anat_ave_to_MSC01_ses01_mpr_t4
            t4
              0.999412 -0.028104  0.019641   -1.4210
              0.028492  0.999401 -0.019621    3.8540
             -0.019077  0.020169  0.999615   -6.1125
              0.000000  0.000000  0.000000    1.0000
            scale: 1.045210
            t4
              0.999412  0.028492 -0.019077    1.1932
             -0.028104  0.999401  0.020169   -3.7681
              0.019641 -0.019621  0.999615    6.2137
              0.000000  0.000000  0.000000    1.0000
            scale: 0.956745
            Writing: MSC01_ses01_mpr_to_MSC01_ses01_anat_ave_t4

      .. tab-item:: 🏷️ Case 2: Custom Output Name & Suppressing Scale (-u)

         If your input :term:`t4file` uses a custom filename or resides in another directory where you want the output saved, specify ``<inv_t4file>`` explicitly. Pass ``-u`` when you want to invert the spatial geometry without carrying over an intensity scaling factor (for example, before applying the transform to quantitative maps or binary masks).

         **1. Execute Command:**

         .. code-block:: bash

            t4_inv /data/reg/subj01_bold_to_t1w.mat /data/reg/subj01_t1w_to_bold_noscale_t4 -u

         **2. Output File Contents:**

         The resulting file contains the command provenance header and the inverted :math:`4 \times 4` matrix with no ``scale:`` line:

         .. code-block:: text

            #t4_inv /data/reg/subj01_bold_to_t1w.mat /data/reg/subj01_t1w_to_bold_noscale_t4 -u
            #$Id: t4_inv.c,v 1.2 2025/02/05 05:16:09 avi Exp $
            t4
              0.998810  0.041205 -0.025814    2.1045
             -0.040612  0.998914  0.022831   -4.3310
              0.026736 -0.021754  0.999406    5.8920
              0.000000  0.000000  0.000000    1.0000

      .. tab-item:: ⚠️ Common Errors
         :class-label: tab-error

         .. tab-set::

            .. tab-item:: ❌ Non-Standard Filename Without Explicit Output
               :class-label: tab-error

               **Cause:** Omitting ``<inv_t4file>`` when the input filename does not follow the ``<source>_to_<target>_t4`` naming pattern.

               **Command Attempt:**

               .. code-block:: bash

                  t4_inv rigid_align.t4

               **Observed Behavior:**

               ``t4_inv`` reads and prints the input matrix to the terminal, then exits silently with status ``1`` without creating an output file because ``_to_`` is missing from ``rigid_align.t4``.

               .. admonition:: Resolution
                  :class: warning

                  Provide the output filename explicitly as the second positional argument:

                  .. code-block:: bash

                     t4_inv rigid_align.t4 rigid_align_inv.t4

            .. tab-item:: ❌ Missing or Malformed Input File
               :class-label: tab-error

               **Cause:** Passing a nonexistent path, a typo in ``<t4file>``, or a non-ASCII file (such as a ``.4dfp.img`` binary volume) instead of a :term:`t4file`.

               **Error Output:**

               .. code-block:: text

                  t4_inv: subj01_mpr_to_711-2B_t4 read error

               .. admonition:: Resolution
                  :class: warning

                  Verify that the input :term:`t4file` exists, has read permissions, and contains four valid rows of four numeric values.

            .. tab-item:: ❌ Unwritable Output Path
               :class-label: tab-error

               **Cause:** Specifying an output path in a directory that does not exist or lacks write permissions.

               **Error Output:**

               .. code-block:: text

                  t4_inv: /nonexistent_dir/subj01_inv_t4 write error

               .. admonition:: Resolution
                  :class: warning

                  Ensure the target directory exists and you have write permissions before running ``t4_inv``.