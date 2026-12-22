PEP: MMMM
Title: Nibbler: Buffered I/O on a List of Buffers
Author: Cody Maloney <cmaloney@theoreticalchaos.com>
Discussions-To: Pending
Status: Draft
Type: Standards Track
Created: 14-Nov-2026
Python-Version: 3.16
Post-History: Pending


.. TODO: PEP editors haven't assigned numbers; NNNN (thread-safe I/O) and
   MMMM (nibbler) are placeholders. Once assigned: rename the files, set the
   PEP headers, turn "PEP NNNN"/"PEP MMMM" into :pep: references, and update
   .github/CODEOWNERS.

.. TODO: outline only; the prose is to be written by the author.


Abstract
========

Rewrite the Buffered I/O module around a "nibbler" model that mirros the list of
buffers found in TextIOWrapper. There are a lot of system permutations for I/O
so make the changes available to the community in `main` to ease compatibiltiy,
performance, and correctness validation across the ecosystem. Keep the new
implementation in an `_ionibbler` module which will be removed when the PEP
reaches a terminal state replacing relevant `_io` sections only if reaching
Final.

Motivation
==========

* Buffered I/O is slower than raw I/O, so the stdlib bypasses it:

  * ``pathlib.Path.read_bytes()`` opens with ``buffering=0``
  * ``.pyc`` writing used ``FileIO`` directly (bugs; no longer used)

* Goal: Buffered I/O cheap enough that nothing needs to bypass it (bounds
  in `Performance`_)


Specification
=============

Overview
--------

* The nibbler at a high level: buffered I/O built on a list of buffers

The Nibbler Model
-----------------

* List of buffers:

  * no allocation for a single large write
  * bytes already in memory are kept, not copied
  * ``writev()`` of multiple buffers

* No continuous position tracking:

  * ``tell()`` only when needed
  * fewer system calls per file read

* Ordered operations are kept
* Enables ``buffer_size=0`` (a new capability; defaults don't change)
* Two locks, one ``writev()``: an append lock guards the buffer list, a
  syscall lock serializes writes to the file descriptor
* Thread scalability:

  * faster serialized I/O by default (compatible)
  * per-task or per-thread buffer lists (opt-in)

* Bug fixes: interleaved read and write, writes on AIX consoles

Parallel Implementations and Feature Flags
------------------------------------------

* Both implementations in tree, in parallel, for comparison
* Run-time switch (feature flag)
* Compile-time switch (feature flag)
* Each flag has a delete date; if the work is abandoned, delete on that
  date (bus factor)
* Additional flags for known breaking changes (``open(buffering=0)``
  improves safety but breaks tests)
* Easy to switch off on finding broken behaviour, and back on after the
  fix
* Steering Council issue for the feature flags (not yet filed)
* :mod:`!_pyio` (`python/steering-council#372`_)

Crowd-Sourced Feedback
----------------------

* An I/O benchmark and test tool anyone can run: same hardware, same
  build, both I/O stacks


Performance
===========

* Bounds, not hard numbers:

  * buffered and unbuffered use cases: within 5% of the current
    implementation
  * interleaved read and write may be slower; those use cases need to be
    convertible to :class:`~io.BytesIO` or :class:`~io.StringIO`

* Measured with the pyperformance benchmarks that do I/O (for example
  ``pathlib``, ``stdlib_startup``, ``sphinx``) and I/O microbenchmarks


Rationale
=========

.. TODO


Backwards Compatibility
=======================

.. TODO


Security Implications
=====================

.. TODO


How to Teach This
=================

.. TODO


Reference Implementation
========================

.. TODO: link the pushed branches on the fork.


Rejected Ideas
==============

.. TODO


Open Issues
===========

.. TODO


Acknowledgements
================

.. TODO


Reference Material
==================

* `Reworking buffered I/O in CPython`_
* :pep:`3116`, "New I/O"
* :pep:`475`, "Retry system calls failing with EINTR"
* `python/steering-council#372`_, "PEP 399: exception to remove ``io``
  module Python implementation ``_pyio``"


Footnotes
=========

.. _Reworking buffered I/O in CPython:
   https://discuss.python.org/t/reworking-buffered-i-o-in-cpython/90019

.. _python/steering-council#372:
   https://github.com/python/steering-council/issues/372


Change History
==============

.. TODO: add an entry per Post-History update, newest first.


Copyright
=========

This document is placed in the public domain or under the
CC0-1.0-Universal license, whichever is more permissive.
