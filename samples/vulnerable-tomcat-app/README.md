# Sample: vulnerable embedded Tomcat (Gradle)

Minimal Spring Boot web app used to pilot the `java-vulnerability-remediation` skill.

- Build: **Gradle** (wrapper 8.12.1)
- Original baseline: Spring Boot **3.3.5** (managed embedded Tomcat **10.1.31**, CVE-2024-56337)
- After remediation: Spring Boot **3.3.13** (manages Tomcat **10.1.42**)
- Finding fixture: `scanner-findings/sonatype-finding-cve-2024-56337.md`
- Report: `REMEDIATION-REPORT.md`
- Requires JDK 21

```bash
export JAVA_HOME="$(brew --prefix openjdk@21)/libexec/openjdk.jdk/Contents/Home"
./gradlew test bootJar
./gradlew dependencyInsight --dependency tomcat-embed-core --configuration runtimeClasspath
```
