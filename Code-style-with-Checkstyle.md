TUM Campus App employs [Checkstyle](http://checkstyle.sourceforge.net) in its Gradle build as an additional task.

Normally, under Gradle documentation, [checkstyle plugin](https://docs.gradle.org/current/userguide/checkstyle_plugin.html) should autogenerate tasks, but apparently that's not the case because of [Gradle Android plugin](https://github.com/gradle/gradle/issues/4540#issuecomment-369276411).

Task description in Gradle build file can be [found here](https://github.com/TCA-Team/TumCampusApp/blob/master/checkstyle.gradle). It is important for Continuous Integration workers that an XML report is generated in specified location.

The checkstyle configuration itself can be [found here](https://github.com/TCA-Team/TumCampusApp/blob/master/config/checkstyle/checkstyle.xml). It is a copy of [Android okhttp checkstyle.xml](https://android.googlesource.com/platform/external/okhttp/+/jb-mr1-dev/checkstyle.xml) with some alterations.

For more options on how-to enhance/modify configuration check [Checkstyle website](http://checkstyle.sourceforge.net)