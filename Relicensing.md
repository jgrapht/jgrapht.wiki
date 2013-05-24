## Background

The Eclipse Software Foundation, however, decided to disallow LGPL libraries in their projects (http://mmilinkov.wordpress.com/2009/04/30/lgpl-pain/). The similar issue applies for projects under the hood of the Apache Software Foundation (http://www.apache.org/legal/3party.html).

LGPL forces users to publish code changes within JGraphT. As the Eclipse Public License ([EPL](http://www.eclipse.org/legal/epl-v10.html)) also forces this and is compatible with the regulations of the Apache Software Foundation ("Category B: Reciprocal Licenses" in http://www.apache.org/legal/3party.html), this initiative is started to *dual license* JGraphT under LGPL and EPL. This has been successfully done for the [Logback project](http://logback.qos.ch/license.html) and the [qooxdoo project](http://qooxdoo.org/license).

It is not proposed to relicense JGraphT under BSD, MIT, or Apache 2.0 license as it is acknowledge that the authors want modifications of their code being published. These kind of licenses do not enforce that.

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

This also includes future commits. All committers have to agree that their code is covered under *both* licenses and that a user may freely choose between one of the licenses.

## Current Status

This proposal is discussion on the mailing list.