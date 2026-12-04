# Remediation report: DEMO-SONATYPE-2024-56337 / CVE-2024-56337

**Outcome:** Changed; verification incomplete  
**Skill revision:** `f19dc818d5a082e3c1e23d75753f6c8038ebcf42` (`skills/java-vulnerability-remediation`)

## Finding

- Finding ID / CVE: DEMO-SONATYPE-2024-56337 / CVE-2024-56337
- Package coordinates and observed version: `org.apache.tomcat.embed:tomcat-embed-core:10.1.31` (also `tomcat-embed-el` and `tomcat-embed-websocket` at 10.1.31)
- Scanner, scanner severity and evidence source: Sonatype (synthetic fixture) / Critical / `scanner-findings/sonatype-finding-cve-2024-56337.md`
- Vendor severity and advisory (URL, date checked): Important; https://tomcat.apache.org/security-10.html ; checked 2026-12-04
- Affected range and fixed releases: Apache Tomcat 10.1.0-M1 through 10.1.33; fixed in 10.1.34 and later
- Repository and baseline commit: local sample under `samples/vulnerable-tomcat-app` on branch `main` at skill commit `f19dc81` (sample was uncommitted when baseline was taken)

## Dependency ownership

- Dependency path: `spring-boot-starter-web` → `spring-boot-starter-tomcat` → `org.apache.tomcat.embed:tomcat-embed-*`
- Version owner: Spring Boot Gradle plugin + `io.spring.dependency-management` BOM (`tomcat.version` via Boot 3.3.5)
- Affected modules and configurations: single module `com.example:vulnerable-tomcat-app`, configuration `runtimeClasspath` (embedded server)

| Module / artifact | Resolved before | Resolved after | Packaged before | Packaged after |
|---|---|---|---|---|
| tomcat-embed-core | 10.1.31 | 10.1.42 | BOOT-INF/lib/tomcat-embed-core-10.1.31.jar | BOOT-INF/lib/tomcat-embed-core-10.1.42.jar |
| tomcat-embed-el | 10.1.31 | 10.1.42 | BOOT-INF/lib/tomcat-embed-el-10.1.31.jar | BOOT-INF/lib/tomcat-embed-el-10.1.42.jar |
| tomcat-embed-websocket | 10.1.31 | 10.1.42 | BOOT-INF/lib/tomcat-embed-websocket-10.1.31.jar | BOOT-INF/lib/tomcat-embed-websocket-10.1.42.jar |

## Remediation

- Selected path and compatibility rationale: Compatible framework maintenance update — raise the Spring Boot Gradle plugin from **3.3.5 → 3.3.13** (latest 3.3.x). Boot 3.3.7 first managed Tomcat 10.1.34 (vendor fix line); 3.3.13 manages Tomcat **10.1.42**, still on the same Boot minor line, keeps Tomcat embed artifacts aligned, and needs no API migration. Build tool for this sample is Gradle (converted from the initial Maven pilot).
- Alternatives rejected, with reasons:
  1. Narrow `ext['tomcat.version']` / constraint override on Boot 3.3.5 — workable, but a Boot maintenance bump that already manages a fixed Tomcat is preferred when available and keeps the family under dependency management.
  2. Spring Boot 4.x migration — not required for this finding; larger risk with no security benefit beyond the 3.3.x maintenance path.
  3. Runtime/image update — not applicable; Tomcat is embedded in the executable jar, not an external server.
- Policy basis, or assumptions made where no policy is documented: No repository security policy is configured. Assumed same-line Boot maintenance updates and BOM-managed Tomcat upgrades are allowed for this pilot; did not ask for a framework migration because one was not selected and was unnecessary.
- Files changed: `build.gradle` (Boot plugin 3.3.5 → 3.3.13); Maven `pom.xml` removed in favor of Gradle wrapper; supporting sample docs/fixture updates.
- Rejected attempts and why each failed: none (first candidate succeeded).

## Validation

| Check | Command | Scope | Result | Evidence / artifact |
|---|---|---|---|---|
| Dependency resolution | `./gradlew dependencyInsight --dependency tomcat-embed-core --configuration runtimeClasspath` | module / runtimeClasspath | PASS (10.1.42 after; 10.1.31 on 3.3.5 baseline) | Gradle dependencyInsight |
| Build and tests (against baseline) | `./gradlew test bootJar` | module | PASS | Boot 3.3.13 test + bootJar |
| Packaged artifact inspection | `jar tf build/libs/… \| rg tomcat-embed` | executable jar | PASS (all three at 10.1.42) | `build/libs/vulnerable-tomcat-app-0.0.1-SNAPSHOT.jar` (sha256 `b0b3bb257403bc52f1876776dcb1e16822f295eaafeb927d76daefd69e0e2fe8`) |
| Application startup and behavior | `java -jar …` then curl health + `/api/hello` | packaged jar | PASS | log: `Apache Tomcat/10.1.42`; health `{"status":"UP"}`; hello `{"message":"hello"}` |
| Approved scanner rerun | not available | — | NOT RUN | No Sonatype / approved scanner credentials or CI job in this environment |

- Commit / artifact scanned: not available (no approved scanner). Packaged jar above was validated locally.
- Scanner result for this finding: not available
- New or residual findings: not assessed (no scanner)
- Checks not run, with reason and owner: approved scanner rerun — no organization scanner configured for this pilot; owner = adopting team / Sonatype CI job once wired

## Rollback

Set the Spring Boot plugin back to `3.3.5` in `build.gradle` and rebuild:

```bash
# id 'org.springframework.boot' version '3.3.5'
./gradlew clean bootJar
```

## Deployment status

Not deployed. A verified build does not establish that production was updated.
