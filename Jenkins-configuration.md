This wiki page describes Jenkins configuration for *current* Continuous Integration solution.

![image highlighting project configuration link](https://i.imgur.com/bBz38zF.png)

## Build configuration

Every time Jenkins is triggered - on new commit to an existing *Pull Request* - the following is being executed:

![image showing gradle tasks being run](https://i.imgur.com/M9JGISE.png)

## Static source analysis plugins
### Android lint
The configuration is set in [app's build.gradle](https://github.com/TCA-Team/TumCampusApp/blob/master/app/build.gradle). Android lint configuration file can be found [at lint.xml](https://github.com/TCA-Team/TumCampusApp/blob/master/lint.xml)

Jenkins plugin used: [Android Lint Plugin](https://wiki.jenkins.io/display/JENKINS/Android+Lint+Plugin)

Post-build configuration:

![image showing android lint config](https://i.imgur.com/cTT49Ww.png)

### Checkstyle
The configuration is set in [checkstyle gradle file](https://github.com/TCA-Team/TumCampusApp/blob/master/checkstyle.gradle). More about checkstyle configuration can be found at wiki page: [[Code style with Checkstyle]].

Jenkins plugin used: [Checkstyle Plugin](https://wiki.jenkins.io/display/JENKINS/Checkstyle+Plugin)

A post-build task is added to parse generated report:

![image showing checkstyle config](https://i.imgur.com/XiGx0KT.png)

### FindBugs
The configuration is set in [findbugs gradle file](https://github.com/TCA-Team/TumCampusApp/blob/master/findbugs.gradle).

Jenkins plugin used: [FindBugs Plugin](https://wiki.jenkins.io/display/JENKINS/FindBugs+Plugin)

Post-build task:

![image showing findbugs config](https://i.imgur.com/lB5spFC.png)

### PMD
The configuration is set in  [PMD gradle file](https://github.com/TCA-Team/TumCampusApp/blob/master/pmd.gradle)

Jenkins plugin used: [PMD Plugin](https://wiki.jenkins.io/display/JENKINS/PMD+Plugin)

![image showing pmd config](https://i.imgur.com/47sYBf7.png)

### Violations to Github

This plugin publishes violations from various sources to *Pull Request* at Github in the form of inline comments.

Jenkins plugin: [Violation Comments to GitHub Plugin](https://wiki.jenkins.io/display/JENKINS/Violation+Comments+to+GitHub+Plugin)

![image showing config](https://i.imgur.com/pN9lIg5.png)

### JUnit test results

Configuration in [app's gradle file](https://github.com/TCA-Team/TumCampusApp/blob/master/app/build.gradle)

Jenkins plugin: [JUnit Realtime Test Reporter Plugin](https://wiki.jenkins.io/display/JENKINS/JUnit+Realtime+Test+Reporter+Plugin)

![image showing junit config](https://i.imgur.com/im2LttU.png)

### JaCoCo test coverage

Configuration in [jacoco gradle file](https://github.com/TCA-Team/TumCampusApp/blob/master/jacoco.gradle)

Jenkins plugin: [JaCoCo Plugin](https://wiki.jenkins.io/display/JENKINS/JaCoCo+Plugin)

![image showing configuration](https://i.imgur.com/nBuZMss.png)

Values (that are not completely visible in screenshot):
 - **Path to class directories**: `**/build/intermediates/classes/debug, **/build/tmp/kotlin-classes/debug`
 - **Exclusion**: `**/R.class, **/R$*.class, **/*$ViewInjector*.*, **/BuildConfig.*, **/Manifest*.*, **/*Test*.*, android/**/*.*`