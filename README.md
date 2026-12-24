# Gradle BOM sample

This sample starts a Spring application and shows dependency management through
Gradle's built-in platform support. It also has two greeting tasks.

Use Temurin Java 17.0.21.1+2. The wrapper selects Gradle 9.9.4 and checks its
published checksum. Run `./gradlew --no-daemon --no-scan build hello helloV2`.
Run `./gradlew --no-daemon --no-scan run` to start the sample application.

The build uses Spring Boot 4.2.1 and current Groovy/Spock test tools. It removes
an unused Guava dependency and an obsolete constraint that forced SnakeYAML
1.19. Maven Central replaces JCenter. The build-scan plugin and automatic
acceptance of its terms and remote publication have been removed. Builds do
not publish a scan or accept provider terms.

A clean checkout needs the pinned JDK and access to official Gradle and Maven
Central downloads. No account, credential, paid service or deployment is needed.
Hosted validation builds the application, runs the test and greeting tasks,
checks the committed dependency locks, then audits them in a read-only container
with networking disabled. It downloads whole public databases first; no source
or dependency list is submitted to a scanner. A passing build is not installed
or deployed verification.

When dependencies change, regenerate locks with
`./gradlew --no-daemon --no-scan dependencies --write-locks`, review the graph,
and commit the result through a PR. Keep the wrappers and distribution checksum
consistent when upgrading Gradle.
