.. _t4_ident:

Create Identity t4file
======================
.. rubric:: Tool: ``t4_ident``

:bdg-warning:`Legacy name` ``t4_null``

Synopsis
--------

::

   t4_ident <t4file>

Description
-----------

Creates a new :term:`t4file` containing the :math:`4 \times 4` identity transformation matrix.

**Example t4file with an identity matrix**

.. code-block:: text

      t4
        1.000000  0.000000  0.000000    0.0000
        0.000000  1.000000  0.000000    0.0000
        0.000000  0.000000  1.000000    0.0000
        0.000000  0.000000  0.000000    1.0000

Usage
-----

.. list-table::
   :widths: 20 60
   :header-rows: 1

   - - Flag / Option
     - Description
   - - *None*
     - ``t4_ident`` does **not** accept command-line options or flags.

.. important::
   ``t4_ident`` will overwrite existing files passed as ``<t4file>``.

An identity :term:`t4file` is typically used to resample an image onto a new grid without moving it in physical space. Because many 4dfp resampling tools require a transform file as an argument, supplying an identity matrix allows changing voxel resolution, matrix dimensions, or grid orientation without introducing any spatial shift or rotation.

Examples
--------

.. dropdown:: 💡 Click to show/hide usage examples
   :animate: fade-in

   .. tab-set::

      .. tab-item:: 🔄 Case 1: Creating an Identity Transform

         **1. Execute Command:**

         .. code-block:: bash

            t4_ident ident_t4

         **2. Terminal Output:**

         .. code-block:: text

            $Id: t4_ident.c,v 1.1 2007/05/01 02:00:12 avi Exp $
            Writing: ident_t4

         **3. Generated File Contents (``ident_t4``):**

         .. code-block:: text

            #t4_ident ident_t4
            #$Id: t4_ident.c,v 1.1 2007/05/01 02:00:12 avi Exp $
            t4
              1.000000  0.000000  0.000000    0.0000
              0.000000  1.000000  0.000000    0.0000
              0.000000  0.000000  1.000000    0.0000
              0.000000  0.000000  0.000000    1.0000

      .. tab-item:: ⚠️ Common Errors
         :class-label: tab-error

         .. tab-set::

            .. tab-item:: ❌ Missing Output Filename
               :class-label: tab-error

               **Cause:** Running `t4_ident <t4_ident>` without specifying ``<t4file>``.

               **Command Attempt:**

               .. code-block:: bash

                  t4_ident

               **Terminal Output:**

               `t4_ident <t4_ident>` prints its usage message and exits with status ``1``:

               .. code-block:: text

                  $Id: t4_ident.c,v 1.1 2007/05/01 02:00:12 avi Exp $
                  Usage:	t4_ident <t4file>
                  e.g.,	t4_ident vm11b_mpr1_to_711-2B_t4

               .. admonition:: Resolution
                  :class: warning

                  Provide the target output filename as the first positional argument (e.g., ``t4_ident ident_t4``).

            .. tab-item:: ❌ Unwritable Output Path
               :class-label: tab-error

               **Cause:** Specifying an output path in a directory that does not exist or lacks write permissions.

               **Error Output:**

               .. code-block:: text

                  t4_ident: /nonexistent_dir/ident_t4 write error

               .. admonition:: Resolution
                  :class: warning

                  Verify that the parent directory exists and is writable before running `t4_ident <t4_ident>`.