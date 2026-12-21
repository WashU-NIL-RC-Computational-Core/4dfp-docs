.. _stretch_out:

Remove Stretch From t4file
==========================
.. rubric:: Tool: ``stretch_out``

Synopsis
--------

::

    stretch_out <t4file> [<output_t4file>]

Description
-----------

Removes scaling and shear ("stretch") components from a :term:`t4file`, converting it into the nearest rigid-body transformation (pure rotation and translation). 
This converts a 12-DOF :term:`Affine Transformation` into a 6-DOF rigid-body transformation..

Only the upper-left :math:`3 \times 3` submatrix is changed to remove the "stretch". 
The translation vector (column 4) and any multiplicative intensity scale factor stored in the :term:`t4file` are kept in place.

.. note::
    If ``<output_t4file>`` is omitted, ``stretch_out`` writes the output to <t4file>r.


Usage
-----

.. list-table::
   :widths: 20 60
   :header-rows: 1

   - - Flag / Option
     - Description
   - - *None*
     - ``stretch_out`` does **not** accept command-line options or flags.

.. important::
    ``stretch_out`` will overwrite existing files passed as [t4file_new], or <t4file>r.

Examples
--------

.. dropdown:: 💡 Click to show/hide usage examples
    :animate: fade-in

    .. tab-set::

        .. tab-item:: 🧠 Case 1: Recover 6-DOF Alignment

            After running a 12-DOF :term:`Affine Transformation` of a structural T1w scan to :ref:`711-2B <atlas_711-2b>` space, we can strip out the zoom and shear parameters to visually compare a 12-DOF :term:`Affine Transformation` to the 6-DOF alternative.

            **1. Execute Command:**

            .. code-block:: bash

                stretch_out MSC01_ses01_mpr_to_711-2B_111_t4

            **2. Terminal Output:**

            .. code-block:: text

                Writing: MSC01_ses01_mpr_to_711-2B_111_t4r

            **3. Matrix Comparison:**

            Notice how the :math:`3 \times 3` rotation/scale block has changed, while the fourth translation column and ``scale`` parameter remain in place:

            .. grid:: 1 2 2 2
                :gutter: 2

                .. grid-item-card:: 📄 Input Affine Matrix (``*_t4``)

                    

                .. grid-item-card:: 📄 Output Rigid Matrix (``*_t4r``)           

        .. tab-item:: ⚠️ Common Errors
            :class-label: tab-error

            .. tab-set::

                .. tab-item:: ❌ Missing or Unreadable Input ``t4`` File
                    :class-label: tab-error

                    **Cause:** Passing a nonexistent path, a typo in ``<t4file>``, or passing a ``.4dfp.img`` volume instead of a :term:`t4file`.

                    **Command Attempt:**

                    .. code-block:: bash

                        stretch_out MSC01_ses01_mpr_to_711-2B_t4

                    **Error Output:**

                    .. code-block:: text

                        stretch_out: MSC01_ses01_mpr_to_711-2B_t4 read error

                    .. admonition:: Resolution
                        :class: warning

                        Verify the path and filename of your input :term:`t4file` with ``ls``, and ensure it is a valid :term:`t4file`.
