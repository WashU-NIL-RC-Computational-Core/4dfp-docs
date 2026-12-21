.. _t4_inv:

Invert 4dfp Transform
=====================
.. rubric:: Tool: ``t4_inv``

Synopsis
--------

::

   t4_inv <t4file> [<output_t4file>] [-u]

Description
-----------

Computes the inverse (:math:`T^{-1}`) of a :term:`t4file` :math:`4 \times 4` matrix. Calculating the inverse will reverse the mapping direction between source and target spaces. For example, inverting ``A_to_B_t4`` produces ``B_to_A_t4``.

If the input :term:`t4file` includes a multiplicative intensity ``scale:`` parameter, ``t4_inv`` also computes its reciprocal (:math:`1 / \text{scale}`) unless suppressed with ``-u``.

.. note::
   If ``<inv_t4file>`` is omitted, ``t4_inv`` automatically constructs the output filename in the current working directory by swapping the source and target names around ``_to_`` (e.g., ``scanA_to_scanB_t4`` becomes ``scanB_to_scanA_t4``).

.. important::
   If either input name lacks ``_to_``, ``_t4``, or if the intermediate names do not match, ``t4_inv`` wil exit without creating an output :term:`t4file`. Use ``<output_t4file>`` to fix this.

Usage
-----

.. list-table::
   :widths: 20 60
   :header-rows: 1

   - - Flag / Argument
     - Description
   - - ``-u``
     - Suppresses the multiplicative intensity ``scale:`` field in the output :term:`t4file`.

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

            output

      .. tab-item:: 🏷️ Case 2: Suppressing Scale (-u)

         If your input :term:`t4file` uses a custom filename or resides in another directory where you want the output saved, specify ``<inv_t4file>`` explicitly. Pass ``-u`` when you want to invert the spatial geometry without carrying over an intensity scaling factor (for example, before applying the transform to quantitative maps or binary masks).

         **1. Execute Command:**

         .. code-block:: bash

            t4_inv /data/reg/subj01_bold_to_t1w.mat /data/reg/subj01_t1w_to_bold_noscale_t4 -u

         **2. Output File Contents:**

         The resulting file contains the command provenance header and the inverted :math:`4 \times 4` matrix with no ``scale:`` line:

         .. code-block:: text

            output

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

               observe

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

                  error

               .. admonition:: Resolution
                  :class: warning

                  Verify that the input :term:`t4file` exists, has read permissions, and contains four valid rows of four numeric values.

            .. tab-item:: ❌ Unwritable Output Path
               :class-label: tab-error

               **Cause:** Specifying an output path in a directory that does not exist or lacks write permissions.

               **Error Output:**

               .. code-block:: text

                  error

               .. admonition:: Resolution
                  :class: warning

                  Ensure the target directory exists and you have write permissions before running ``t4_inv``.