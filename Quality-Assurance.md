This wiki page sums up methodologies and measures for TUM Campus App to keep up its excellence.

## Continuous Integration worker

TUM Campus App uses [Jenkins automation server](https://jenkins.io) and is hosted at [server4.wdkk.de](https://server4.wdkk.de/job/TCA-Android/)

[[Jenkins configuration]] wiki page describes how was Jenkins set-up.
## Automated tests

A mix of unit tests and integration tests through [Robolectric](https://github.com/TCA-Team/TumCampusApp/wiki/Writing-tests-with-Robolectric) framework are used.

## Code style

Automated approach on maintaining code style is done through a [Checkstyle task](Code-style-with-Checkstyle)

## Static source analysis

A number of static analysis measures are taken:
 - [**Android lint**](https://developer.android.com/studio/write/lint.html): [configuration file](https://github.com/TCA-Team/TumCampusApp/blob/master/lint.xml)
 - [**FindBugs**](http://findbugs.sourceforge.net): [Gradle task](https://github.com/TCA-Team/TumCampusApp/blob/master/findbugs.gradle), and [exclusion configuration](https://github.com/TCA-Team/TumCampusApp/blob/master/excludeBugsFilter.xml)
 - [**PMD**](https://pmd.github.io): [Gradle task](https://github.com/TCA-Team/TumCampusApp/blob/master/pmd.gradle), and [configuration](https://github.com/TCA-Team/TumCampusApp/blob/master/pmd-ruleset.xml)

## Pull Request helpers

[Violation comments to Github](https://github.com/jenkinsci/violation-comments-to-github-plugin) Jenkins plugin is used to assist by inserting *Codestyle* and statis source analysis violations into specific lines within the change domain. For example [PR #735](https://github.com/TCA-Team/TumCampusApp/pull/735) shows how these comments are inserted.
One of possible downsides of using *Violation comments to Github* is that parser has to exist in order to be able to integrate it within the system. [Violations lib](https://github.com/tomasbjerre/violations-lib/tree/master/src/main/java/se/bjurr/violations/lib/parsers) contains a directory of parsers for reference of personal implementation.