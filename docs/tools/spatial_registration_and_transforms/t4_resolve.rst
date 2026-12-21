.. _t4_resolve:

t4_resolve
==========
.. rubric:: Tool: ``t4_resolve``

Synopsis
--------

t4_resolve <image1> <image2> ...

Description
-----------

compute optimal rigid body transforms connecting a set of images

Usage
-----

.. list-table::
   :widths: 20 60
   :header-rows: 1

   - - Flag / Option
     - Description
   - - ``-m``
     - Generate mat file output.
   - - ``-o<str>``
     - Write resolved output with specified fileroot.
   - - ``-r<flt>``
     - Set VOI rms radius in mm (default=50).
   - - ``-s``
     - Include intensity scale factor in t4 file output.
   - - ``-v``
     - Verbose mode.
   - - ``-w``
     - Weight inversely in proportion to scale in sub file output (sum counts mode).

N.B.:	t4_resolve looks for t4 files <image1>_to_<image2>_t4, <image1>_to_<image3>_t4, ...
N.B.:	t4_resolve automatically strips filename extensions when constructing t4 filenames