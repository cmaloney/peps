PEP: NNNN
Title: Thread-Safe, Lower-Overhead I/O
Author: Cody Maloney <cmaloney@theoreticalchaos.com>
Discussions-To: Pending
Status: Draft
Type: Informational
Created: 14-Nov-2026
Post-History: Pending


.. TODO: PEP editors haven't assigned numbers; NNNN (thread-safe I/O) and
   MMMM (nibbler) are placeholders. Once assigned: rename the files, set the
   PEP headers, turn "PEP NNNN"/"PEP MMMM" into :pep: references, and update
   .github/CODEOWNERS.

.. TODO: outline only; the prose is to be written by the author.


Abstract
========

* Thread-safe, lower-overhead Python I/O


Motivation
==========

* :pep:`3116`'s three layers (Python 3.0, 2007), thread-safe under the GIL:

  * Text: stateful encoders, a list of pending bytes, FileIO or Buffered
    I/O underneath
  * Buffered: one mutable buffer, absolute position in the file
  * Raw: POSIX semantics, ``write()`` may not write all bytes

* Storage changed since 2007: SSD latency and throughput
* Operating systems have lowered their own I/O overhead (for example
  ``io_uring``), which has lowered I/O latencies, so Python's share of
  each I/O call has grown
* The docs' "Multi-threading" section is about 15 years old and doesn't
  cover free threading
* Thread safety, layer by layer, today:

  * FileIO: not thread safe (several members changed at once, no critical
    sections or locking)
  * Buffered: thread safe, but slower than raw I/O; serializes all I/O;
    tracks the exact position; its lock keeps FileIO from concurrent
    changes
  * Text: thread safe(ish); some APIs unsafe; stateful encoders; all data
    copied at least once, usually twice or more; its own buffering

* Work already landed:

  * 3.14: fewer syscalls (cached stat in whole-file ``read()``, no
    ``isatty()`` for regular files, ``Path.read_bytes()`` skips
    buffering, ``os.readinto()``, ``bytearray.resize()``, strace tests
    pinning syscall counts)
  * 3.15: zero-copy bytes (``bytearray`` holds a ``bytes``, no copy in
    ``RawIOBase.read()``), consistent errors and closed checks
  * 3.16: hardening (TextIOWrapper NULL dereferences, ``_pyio.BytesIO``
    GC, raw I/O docs)


Specification
=============

* :class:`~io.FileIO`: free-threading safety (:cpython-issue:`151707`,
  :cpython-issue:`158196`)
* Rewrite Buffered I/O (PEP MMMM)
* Reduce :class:`~io.TextIOWrapper`:

  * no lock of its own (it already keeps no bytes)
  * stateless-encoder check, so text can join gathered writes
  * zero-copy UTF-8 writes (needs access to a ``str``'s UTF-8 bytes
    without a ``bytes`` copy)

* :func:`print` as one ``write()`` call, for whole lines across threads:
  external work by others (`Make print() use a single write() call`_,
  :cpython-issue:`161934`)
* :mod:`!_pyio` (`python/steering-council#372`_)


Rationale
=========

.. TODO: why one umbrella plan, and why split into separate PEPs.


Backwards Compatibility
=======================

* Changing I/O is high-risk:

  * combinatorics: hardware, OS, file system, kind of file (pipe, disk,
    console), mode (blocking, ``O_NONBLOCK``)
  * no CPython I/O benchmark suite
  * docs don't match the implementation (:pep:`475` vs ``read1()``
    making several system calls; thread-safety docs predate free
    threading)
  * Hyrum's law: every observable behaviour is depended on

* Possible breaking changes (for example ``open(buffering=0)`` returning
  a buffered object) will be behind feature flags and follow the Python
  development process (:pep:`387`)
* Feature flags: Steering Council issue (not yet filed)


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

.. _Make print() use a single write() call:
   https://discuss.python.org/t/make-print-use-a-single-write-call/109886

.. _python/steering-council#372:
   https://github.com/python/steering-council/issues/372


Change History
==============

.. TODO: add an entry per Post-History update, newest first.


Copyright
=========

This document is placed in the public domain or under the
CC0-1.0-Universal license, whichever is more permissive.
