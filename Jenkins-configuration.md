This wiki page describes Jenkins configuration for *current* Continuous Integration solution.

<< image highlighting project configuration link >>

## Build configuration

Every time Jenkins is triggered - on new commit to an existing *Pull Request* - the following is being executed:

<< image showing gradle tasks being run >>

## Static source analysis plugins
### Android lint
The configuration is set in << app's build.gradle >>. Android lint configuration file can be found << link to lint.xml >>

Jenkins plugin used: [Android Lint Plugin](https://wiki.jenkins.io/display/JENKINS/Android+Lint+Plugin)

Post-build configuration:

<< image showing android lint config >>

### Checkstyle
The configuration is set in << checkstyle gradle file >>. More about checkstyle configuration << wiki page >>.

Jenkins plugin used: [Checkstyle Plugin](https://wiki.jenkins.io/display/JENKINS/Checkstyle+Plugin)

A post-build task is added to parse generated report:

<< image showing checkstyle config >>

### FindBugs
The configuration is set in << findbugs gradle file >>.

Jenkins plugin used: [FindBugs Plugin](https://wiki.jenkins.io/display/JENKINS/FindBugs+Plugin)

Post-build task:

<< image showing findbugs config >>

### PMD
The configuration is set in  << PMD gradle file >>.

Jenkins plugin used: [PMD Plugin](https://wiki.jenkins.io/display/JENKINS/PMD+Plugin)

<< image showing pmd config >>

### Violations to Github

This plugin publishes violations from various sources to *Pull Request* at Github in the form of inline comments.

Jenkins plugin: [Violation Comments to GitHub Plugin](https://wiki.jenkins.io/display/JENKINS/Violation+Comments+to+GitHub+Plugin)

<< image showing config >>

### JUnit test results

Configuration in << gradle file >>

Jenkins plugin: [JUnit Realtime Test Reporter Plugin](https://wiki.jenkins.io/display/JENKINS/JUnit+Realtime+Test+Reporter+Plugin)

<< image showing junit config >>

### JaCoCo test coverage

Configuration in << gradle file >>

Jenkins plugin: [JaCoCo Plugin](https://wiki.jenkins.io/display/JENKINS/JaCoCo+Plugin)

<< image showing configuration >>

Values (that are not completely visible in screenshot):
 - **Path to class directories**: `**/build/intermediates/classes/debug, **/build/tmp/kotlin-classes/debug`
 - **Exclusion**: `**/R.class, **/R$*.class, **/*$ViewInjector*.*, **/BuildConfig.*, **/Manifest*.*, **/*Test*.*, android/**/*.*`