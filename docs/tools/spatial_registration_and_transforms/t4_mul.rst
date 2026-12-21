.. _t4_mul:

Multiply 4dfp Transforms
========================
.. rubric:: Tool: ``t4_mul``

Synopsis
--------

::

   t4_mul <left_t4file> <right_t4file> [<output_t4file>]

Description
-----------

Concatenates two sequential :term:`t4files <t4file>` into a single composite transform via :math:`4 \times 4` matrix multiplication:

.. math::
   T_{\text{product}} = T_{\text{left}} \cdot T_{\text{right}}

``t4_mul`` will also multiply the ``scale:`` values. **Both** input files must contain a non-zero value. An omitted ``scale:`` is defaulted to ``0`` resulting in the product being ``0``.

Combining intermediate transforms (such as ``A_to_B_t4`` and ``B_to_C_t4`` into ``A_to_C_t4``) allows multi-step registration pipelines to be applied in a single resampling pass with :ref:`t4img_4dfp <t4img_4dfp>`, avoiding cumulative interpolation blurring.

.. note::
   If ``<output_t4file>`` is omitted, ``t4_mul`` uses the input (``<A>_to_<B>_t4`` and ``<B>_to_<C>_t4``) :term:`t4files <t4file>` to construct the output name ``<A>_to_<C>_t4``. 
   
.. important::
   If either input name lacks ``_to_``, ``_t4``, or if the intermediate names do not match, ``t4_mul`` wil exit without creating an output :term:`t4file`. Use ``<output_t4file>`` to fix this.

Usage
-----

.. list-table::
   :widths: 20 60
   :header-rows: 1

   - - Flag / Option
     - Description
   - - *None*
     - ``t4_mul`` does **not** accept command-line options or flags.

.. warning::
   * Matrix multiplication ordering cannot be swapped (non-commutative). Always pass transforms in sequential space order: ``<A>_to_<B>_t4`` first and ``<B>_to_<C>_t4`` second to go from ``<A>`` to ``<C>``.

Examples
--------

.. dropdown:: 💡 Click to show/hide usage examples
   :animate: fade-in

   .. tab-set::

      .. tab-item:: 🔗 Case 1: Concatenating Sequential Transforms

         In this example, we will combine a functional-to-structural transform with a structural-to-atlas transform. Since our input :term:`t4files <t4file>` follow the naming convension, we can omit ``<output_t4file>`` and let ``t4_file`` use the default naming convention.

         **1. Execute Command:**

         .. code-block:: bash

            t4_mul MSC01_ses01_anat_ave_to_MSC01_ses01_mpr_t4 MSC01_ses01_mpr_to_711-2B_t4

         **2. Terminal Output:**

         .. code-block:: text

            terminal output

         **3. Generated File Contents:**

         .. code-block:: text

            results

      .. tab-item:: ⚠️ Common Errors
         :class-label: tab-error

         .. tab-set::

            .. tab-item:: ❌ Mismatched Intermediate Spaces or Non-Standard Filenames
               :class-label: tab-error

               **Cause:** Omitting ``<product_t4file>`` when the target space of ``<left_t4file>`` does not match the source space of ``<right_t4file>``, or when either filename lacks ``_to_`` and ``_t4``.

               **Command Attempt:**

               .. code-block:: bash

                  t4_mul subj01_bold_to_t1w_t4 subj01_mpr_to_711-2B_t4

               **Observed Behavior:**

               observe behavior

               .. admonition:: Resolution
                  :class: warning

                  Verify that both transforms share the exact same intermediate space (e.g., ``t1w``), or supply ``<product_t4file>`` explicitly as the third argument when the filenames differ:

                  .. code-block:: bash

                     t4_mul subj01_bold_to_t1w_t4 subj01_mpr_to_711-2B_t4 subj01_bold_to_711-2B_t4

            .. tab-item:: ❌ Reversed Transform Order
               :class-label: tab-error

               **Cause:** Passing ``<B>_to_<C>_t4`` before ``<A>_to_<B>_t4``.

               **Observed Behavior:**

               observe behavior

               .. admonition:: Resolution
                  :class: warning

                  Always order inputs from initial source to final target: ``<A>_to_<B>_t4`` followed by ``<B>_to_<C>_t4``.

            .. tab-item:: ❌ Missing or Unreadable Input File
               :class-label: tab-error

               **Cause:** Passing a nonexistent path, a typo in either input filename, or a non-ASCII file instead of a :term:`t4file`.

               **Error Output:**

               .. code-block:: text

                  error

               .. admonition:: Resolution
                  :class: warning

                  Confirm that both input files exist, are readable, and contain valid :math:`4 \times 4` transformation matrices.