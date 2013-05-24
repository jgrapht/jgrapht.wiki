## Background

Currently, the JGraphT project is released under the LGPL.
The Eclipse Software Foundation, however, decided to disallow LGPL libraries in their projects (http://mmilinkov.wordpress.com/2009/04/30/lgpl-pain/). A similar issue applies for projects under the umbrella of the Apache Software Foundation (http://www.apache.org/legal/3party.html).

LGPL requires users to publish code changes within JGraphT. As the Eclipse Public License ([EPL](http://www.eclipse.org/legal/epl-v10.html)) also requires this and is compatible with the regulations of the Apache Software Foundation ("Category B: Reciprocal Licenses" in http://www.apache.org/legal/3party.html), we've started this initiative to *dual license* JGraphT under LGPL and EPL. This has been successfully done for the [Logback project](http://logback.qos.ch/license.html) and the [qooxdoo project](http://qooxdoo.org/license).

It is not proposed to relicense JGraphT under BSD, MIT, or Apache 2.0 license as it is acknowledged that the original authors may want modifications of their code being published, and these kind of licenses do not enforce that.

## Proposal 

It is proposed to relicense JGraphT under the following terms:

    JGraphT Licensing Information
    =============================

    JGraphT may be used under the terms of either the

     * GNU Lesser General Public License (LGPL) 2.1
       http://www.gnu.org/licenses/lgpl-2.1.html

    or the

     * Eclipse Public License (EPL)
       http://www.eclipse.org/org/documents/epl-v10.php

    As a recipient of JGraphT, you may choose
    which license to receive the code under.

This also includes future commits. Contributions will only be accepted with the agreement of the contributor that their code is covered under *both* licenses and that a user may freely choose between one of the licenses.

## Contribution History

Contributions to JGraphT have up to this point been LGPL-only, with no Copyright License Assignment (CLA) required from contributors.  As such, relicensing requires seeking the consent of all contributors (or possibly removing contributions for which such consent has been withheld).  We will make a best effort to contact all past contributors and request their consent.  JGraphT has a long history (going back ten years to 2003), including many small contributions from one-time contributors.  If we don't hear back from someone within a few months, we'll assume *Qui tacet consentiret*.

## Current Status

This proposal is under discussion on the mailing list.