.. _t4_factor:

Decompose t4file
================
.. rubric:: Tool: ``t4_factor``

Synopsis
--------

::

   t4_factor <t4file>

Description
-----------

``t4_factor`` *factors* the upper-left :math:`3 \times 3` linear submatrix and translation column of a :term:`t4file` and prints out the results.

The four 3-component rows (12 geometric affine parameters) printed are:

.. list-table::
   :widths: 24 18 20 38
   :header-rows: 1

   * - Output Row
     - Units
     - Affine Parameters
     - Interpretation
   * - ``displacement (mm)``
     - Millimeters
     - Translation
     - Linear translation (:math:`\Delta x, \Delta y, \Delta z`).
   * - ``rotation (deg)``
     - Degrees
     - Rotation
     - Rigid-body rotation angles around the X, Y, and Z axes.
   * - ``stretch (factor)``
     - Multiplicative ratio
     - Stretch (Magnitude)
     - Linear scaling factors. A value of ``1.0`` indicates no scaling; values above or below ``1.0`` indicate expansion or contraction.
   * - ``stretch ang (deg)``
     - Degrees
     - Stretch (Orientation)
     - Orientation angles defining the stretch/shear axes.

.. note::
   ``t4_factor`` never creates or modifies files on disk.

Usage
-----

.. list-table::
   :widths: 20 60
   :header-rows: 1

   - - Flag / Option
     - Description
   - - *None*
     - ``t4_factor`` does **not** accept command-line options or flags.

Examples
--------

.. dropdown:: 💡 Click to show/hide usage examples
   :animate: fade-in

   .. tab-set::

      .. tab-item:: 🔍 Case 1: Inspecting a t4file

         Run ``t4_factor`` on a :term:`t4file` to review the estimated translations, rotations, and spatial scaling before resampling a structural scan into atlas space.

         **1. Execute Command:**

         .. code-block:: bash

            t4_factor MSC01_ses01_mpr_to_711-2B_t4

         **2. Terminal Output:**

         .. code-block:: text

            output

      .. tab-item:: ⚠️ Common Errors
         :class-label: tab-error

         .. tab-set::

            .. tab-item:: ❌ Missing Input Argument
               :class-label: tab-error

               **Cause:** Running ``t4_factor`` without specifying ``<t4file>``.

               **Command Attempt:**

               .. code-block:: bash

                  t4_factor

               **Terminal Output:**

               ``t4_factor`` prints its usage line and exits with status ``1``:

               .. code-block:: text

                  error

               .. admonition:: Resolution
                  :class: warning

                  Pass the path to an existing :term:`t4file` as the first argument.

            .. tab-item:: ❌ Missing or Unreadable Input File
               :class-label: tab-error

               **Cause:** Passing a nonexistent filename, a typo, or a non-ASCII file instead of a :term:`t4file`.

               **Error Output:**

               .. code-block:: text

                  error

               .. admonition:: Resolution
                  :class: warning

                  Verify that ``<t4file>`` exists, is readable, and contains a valid :math:`4 \times 4` transformation matrix.