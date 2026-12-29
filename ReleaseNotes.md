<div style="text-align:right"><img src="https://raw.githubusercontent.com/gematik/gematik.github.io/master/Gematik_Logo_Flag_With_Background.png" width="250" height="47" alt="gematik GmbH Logo"/> <br/> </div> <br/>

# Release Notes spring-parent
## Release 4.2.2
- Updated service-base to version 3.2.4

## Release 4.2.1
- Updated minor/patch versions of dependencies

## Release 4.2.0
- Updated minor/patch versions of dependencies
- updated spring-boot to 4.2.0

## Release 4.1.23
- removed pinned Versions

## Release 4.1.22
- Updated minor/patch versions of dependencies
- updated jackson versions

## Release 4.1.21
- Updated service-base to version 3.2.3
- Updated minor/patch versions of dependencies

## Release 4.1.20
- Updated jdbc-postgres to 42.7.15
- updated service-base to 3.2.1

## Release 4.1.19
- added guava to dependency management

## Release 4.1.18
- Updated spring-boot-starter-parent to 4.1.3
- updated notification-builder-library to 9.5.0
- updated fhir-parser-library to 2.8.0
- updated hapi.fhir to 8.10.3
- updated hl7 to 6.9.12

## Release 4.1.17
- updated service-base to 3.2.0

## Release 4.1.16
- Updated minor/patch versions of dependencies

## Release 4.1.15
- Updated minor/patch versions of dependencies

## Release 4.1.14
- Updated minor/patch versions of dependencies
- clamped okio version to 3.18.2 for supporting span sending to opentelemetry collector

## Release 4.1.13
- manage all Jackson modules version via dependency-management to fix CVE-2026-68497
- Updated minor/patch versions of dependencies

## Release 4.1.12

## Release 4.1.11
- removed spring-cloud-contract-wiremock dependency from dependencies-feign profile
- added jetty-ee10-bom to dependency-management due to wiremock dependency version conflict
- updated jackson-core via dependency-management to fix CVE-2026-68498

## Release 4.1.10
- Updated minor/patch versions of dependencies

## Release 4.1.9
- updated spring dependencies:
    - spring-boot-starter-parent to 4.1.1
    - spring-cloud to 2025.1.3
  
## Release 4.1.8
- updated netty to 4.2.16.Final and apache httpcore5 to 5.4.3 due to CVEs

## Release 4.1.7
- updated service-base to 3.1.1

## Release 4.1.6
- updated notification-builder-library to 9.4.1

## Release 4.1.5
- updated notification-builder-library to 9.4.0

## Release 4.1.4
- clamped postgres version

## Release 4.1.3
- updated dependencies:
    - springboot to 4.1.0
    - asm to 9.10.1
    - nimbus-jose-jwt to 10.9.1
    - spring-cloud to 2025.1.2
    - enforcer plugin to 3.6.3
    - jacoco plugin to 0.8.15
    - surefire plugin to 3.5.6
    - compiler plugin to 3.15.0
    - cyclonedx plugin to 2.9.2
    - swagger-ui to 5.32.11
    - openapi-generator-maven-plugin to 7.24.0
    - central-publisher plugin to 0.11.0
    - error_prone_annotations to 2.50.0
    - bouncycastle to 1.85
    - wiremock to 4.2.2

## Release 4.1.2
- updated notification-builder-library to 9.3.0

## Release 4.1.1
- updated notification-builder-library to 9.2.9

## Release 4.1.0
- updated service-base to 3.1.0

## Release 4.0.6
- updated spring-boot-starter-parent to 4.0.7
- updated pipeline to use a Jira Ticket ID if set

## Release 4.0.5
- updated notification-builder-library to 9.2.8
- updated service-base to 3.0.1

## Release 4.0.4
- updated service-base to 3.0.0

## Release 4.0.3
- added spring-boot-starter for Micrometer Metrics and OpenTelemetry in webservice profile

## Release 4.0.2
- updated some dependencies (just bugfix versions) due to CVEs 

## Release 4.0.1
- Updated Spring Boot to version 4.0.6
- updated notification-builder-library to version 9.2.5
- always dependency on service-base

## Release 4.0.0
- Updated Spring Boot to version 4.x
- new profile 'dependencies-database'

## Release 2.16.1
- updated notification-builder-library to version 9.2.4

## Release 2.16.0
- updated spring-boot-starter-parent to version 3.5.14
- updated nimbus-jose-jwt to version 10.9
- updated spring-cloud to version 2025.0.2
- set version of bouncycastle to 1.84 because of CVEs
- set version of jackson-databind to 3.1.2 because of CVEs

## Release 2.15.9
- updated service-base to version 2.15.0

## Release 2.15.8
- remove fixed opentelemetry versions
- updated notification-builder-library to version 9.2.3

## Release 2.15.7
- added ReleaseNotes check to pipelines
- updated spring-boot-starter-parent to version 3.5.13

## Release 2.15.6
- updated service-base to version 2.14.1

## Release 2.15.5
- updated service-base to version 2.14.0

## Release 2.15.4
- updated notification-builder-library version

## Release 2.15.3
- updated service-base to version 2.13.1

## Release 2.15.2
- updated spring-boot-starter-parent to version 3.5.12

## Release 2.15.1
- updated commons-text to 1.15.0

## Release 2.15.0
- updated java to version 25

## Release 2.14.23
- updated spring-boot-starter-parent to version 3.5.11
 
## Release 2.14.22
- updated service-base to version 2.11.1

## Release 2.14.21
- updated notification-builder-library to version 9.1.0

## Release 2.14.20
- updated spring-boot-starter-parent to version 3.5.10
- updated hapi-fhir to version 8.6.0
- updated fhir-parser-library to version 2.6.3
- updated springdoc to version 2.8.15
- updated swagger-ui to version 5.31.0
- updated openapi-generator-maven-plugin to version 7.19.0
- updated opentelemetry-api-incubator to version 1.58.0-alpha
- updated opentelemetry-semconv to version 1.37.0
- updated nimbus-jose-jwt to version 10.7
- updated error_prone_annotations to version 2.46.0
- updated spring-cloud to version 2025.0.1

## Release 2.14.19
- updated notification-builder-library to version 9.0.10

## Release 2.14.18
- updated notification-builder-library to version 9.0.9

## Release 2.14.17
- updated service-base to version 2.10.1

## Release 2.14.16
- updated notification-builder-library to version 9.0.8

## Release 2.14.15
- updated notification-builder-library to version 9.0.7

## Release 2.14.14
- updated service-base to version 2.10.0

## Release 2.14.13
- added annotationProcessorPaths for lombok

## Release 2.14.12
- updated service-base to version 2.9.0

## Release 2.14.11
- updated apache-commons-lang3 to 3.20.0

## Release 2.14.10
- updated Plugins and Libraries 

## Release 2.14.9
- updated notificaiton-builder-library to version 9.0.4

## Release 2.14.8
- updated notification-builder-library to version 9.0.3 

## Release 2.14.7
- update notification-builder-library to version 9.0.2

## Release 2.14.6
- SpringDoc-Version compatibility to spring-parent 3.x.x

## Release 2.14.5
- update notification-builder-library to version 9.0.1

## Release 2.14.4
- downgrade spring boot dependencies to version 3.5.8

## Release 2.14.3
- updated notification-builder-library to version 9.0.0
- updated spring-boot-dependencies to version 4.0.0
- updated springdoc to version 3.0.0
- updated commons-lang3 to version 3.20.0
- updated ospo-resources to version 1.3.2
- updated fhir parser library to version 2.6.2
- updated webjars swagger-ui to version 5.30.2
- updated com.google.protobuf-protobuf to version 4.33.1
- updated error_prone_annotations to version 2.44.0
- updated commons-io to 2.21.0
- updated opentelemetry-api-incubator to 1.56.0-alpha
- updated com.nimbusds-nimbus-jose-jwt to version 10.6
- updated openapi-generator-maven-plugin to version 7.17.0

## Release 2.14.2
- updated notification-builder-library to version 8.0.0

## Release 2.14.1
- Revert hl7-version to 6.5.27

## Release 2.14.0
- Updated SpringBoot to 3.5.7
- updated fhir parser library to 2.6.1
- updated hl7-version to 6.6.7
- updated plugins to newest versions

## Release 2.13.5
- Updated Notification Builder Library to 7.4.0
- updated service-base from 2.7.2 to 2.8.1

## Release 2.13.4
- Updated logback to 1.5.19

## Release 2.13.3
- Updated Notification Builder Library to 7.3.1

## Release 2.13.2
- Updated SrpingBoot to 3.5.6

## Release 2.13.1
- Updated Notification Builder Library to 7.2.0

## Release 2.13.0
- Updated Notification Builder Library and FHIR Parser Library

## Release 2.12.14
- Updated HAPI FHIR to 8.4.0 

## Release 2.12.13
- Bump de.gematik.demis:notification-builder-library from 6.3.9 to 7.0.0
- Bump org.springframework.boot:spring-boot-starter-parent from 3.5.4 to 3.5.5
- Bump com.nimbusds:nimbus-jose-jwt from 10.4 to 10.4.2
- Bump io.opentelemetry:opentelemetry-api-incubator from 1.52.0-alpha to 1.53.0-alpha.
- Bump org.webjars:swagger-ui from 5.26.2 to 5.27.0

## Release 2.12.12
- notification-builder-library 6.3.8 to 6.3.9

## Release 2.12.11
- notification-builder-library 6.3.7 to 6.3.8

## Release 2.12.10
- notification-builder-library 6.3.6 to 6.3.7

## Release 2.12.9
- Notification-Builder-Library version to 6.3.6

## Release 2.12.8
- spring-boot-starter-parent from 3.5.3 to 3.5.4
- fixed license text
- commons-io from 2.19.0 to 2.20.0

## Release 2.12.7
- updated dependencies (Dependabot)

## Release 2.12.6
- Updated Notification-Builder-Library to 6.3.5

## Release 2.12.5
- Updated Notification-Builder-Library to 6.3.3

## Release 2.12.4
- Updated common-lang3 to fix CVE
- Updated Notification-Builder-Library to 6.3.2

## Release 2.12.3
- Updated Notification-Builder-Library to 6.3.1

## Release 2.12.2
- Updated Notification-Builder-Library to 6.3.0

## Release 2.12.1
- Updated SpringBoot to 3.5.3

## Release 2.12.0
- Updated SpringBoot to 3.5.2
- Updated HAPI FHIR to 8.2.0

## Release 2.11.0
- Updated Plugin for Maven Central

## Release 2.10.0
- Updated SpringBoot to 3.5.0

## Release 2.9.1
- Updated SpringBoot to 3.4.6
- Updated internal dependencies

## Release 2.9.0
- Updated service-base with change of default Traces Format (W3C)
- Updated internal dependencies

## Release 2.8.1
- Fixed issue preventing to generate OpenAPI Specifications under Windows
- Updated internal dependencies

## Release 2.8.0
- Updated ospo-resources for adding additional notes and disclaimer

## Release 2.7.2
- Updated SpringBoot to 3.4.4
- Updated internal dependencies

## Release 2.7.1
- Fixed Issue with Swagger UI
 
## Release 2.7.0
- Updated OSPO-Guidelines and checks
- Add handling for Maven-Central release
- Create test.jar as additional artifact
- Update internal dependencies

## Release 2.6.0
- Updated HAPI FHIR to 8.0.0
- Update SpringDoc

## Release 2.5.4
- Update internal dependencies
- Update Spring Boot to 3.4.3
- Downgrading PostgreSQL driver because of PGBouncer mapping issues

## Release 2.5.3
- Update internal dependencies
- Update Spring Boot to 3.4.2
- Update internal pipelines
- Add license-maven-plugin to check/add license headers and download licenses

## Release 2.5.2
- Update service-base to add actuator probes
- Update internal dependencies

## Release 2.5.1
- Update dependencies

## Release 2.5.0
- Update Spring Boot to 3.4.1
- Updated HAPI FHIR to 7.6.1
- Update dependencies

## Release 2.4.2
- Update dependencies

## Release 2.4.1
- Add dependency track
- Update Spring Boot to 3.4.0 
- Update dependencies

## Release 2.4.0
- Updated Spring Boot to 3.4.0
- Updated HAPI FHIR to 7.6.0

## Release 2.3.13
- Updated Spring Boot to 3.3.5