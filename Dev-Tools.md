Developer Tools
=========

Git
---
We use Git and Github for all our open source code repositories.  For a quick introduction on using git checkout Code School's [Try Git](https://www.codeschool.com/courses/try-git) course.  For an introduction to our way of using Github, checkout our [Github Workflow](https://github.com/SpectraLogic/ds3_docs/wiki/Github-Workflow).

**Note**: It's important that when you install git from [Git-SCM.com](http://git-scm.com) on Windows that you make sure the following bullet is checked when installing: `Checkout as it, checkin unix style line ending`

This is important so that all newlines are consistent across all the repos and helps prevent some git conflicts due to newlines.

Travis Ci
---------
Travis ci is used to run our SDK unit tests before any pull request can be merged to the master branch in the SpectraLogic github repo.  The status of all the builds currently running can be seen here: [Travis Ci Dashboard](https://travis-ci.org/SpectraLogic/)

Bintray
-------
Bintray is used to host all of the Java Jar files.  Eventually bintray will also be used to host and debian or rpm builds for various linux distros.  An overview of all the jar/binaries can be viewed here: [Bintray Dashboard](https://bintray.com/spectralogic)

Docker
------
Docker is used to run all of our CI tests from Jenkins.  All of our Docker containers can be viewed here: [Docker Dashboard](https://hub.docker.com/u/spectralogic/dashboard/)

Hipchat
-------
Hipchat is used to support more active communication between developers.  To get started with hipchat send an email to ryanmo@spectralogic.com to receive an invite.

Gradle
------
Gradle is used to build all of the java projects that are hosted by spectra logic on github.  A basic understanding of gradle is recommended and a good introduction can be viewed here: [Gradle Introduction](https://spring.io/guides/gs/gradle/#_build_your_project_with_gradle_wrapper)

NUnit
------
Nunit runs the .NET unit tests on your desktop. If it passes NUnit, it will likely pass Travis Ci.
[Nunit](http://www.nunit.org/index.php?p=download)

Fiddler
------
Fiddler is a web proxy that lets you examine the requests and responses. Installs on .NET, but shows all traffic.
[Fiddler](http://www.telerik.com/fiddler)

ZAP Attack Proxy
------
ZAP Attack Proxy is a proxy server that you can use instead of Fiddler.  This is useful when developing on Linux or Mac platforms.
[ZAP Attack Proxy](https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project)