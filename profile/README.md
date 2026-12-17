# DaShaun Carter

**Spring Developer Advocate at Broadcom.** Every public repo in this org is a demo you can clone, run, and show.

I love my job, and I'm jazzed that you're here. I spend my days helping teams get Spring applications current, secure, and fast on Tanzu Platform and Cloud Foundry. When I show something on stage or in a customer session, the code lands here.

<br>

## Show it to executives

Slides on top, a real terminal underneath, and the numbers on screen come from the run in front of the room. Each deck replays a recording when there's no live server.

- **[continuous-remediation-migration-exec](https://github.com/dashaun-tanzu/continuous-remediation-migration-exec)**<br>
  Thirty minutes, four live demos: Spring Boot 2.6 to 4.2 (202 CVEs to zero), MuleSoft 4 to Spring Boot 4.2, and a fleet remediated in the background on Cloud Foundry
- **[saa-patch-2-6-grype-exec](https://github.com/dashaun-tanzu/saa-patch-2-6-grype-exec)**<br>
  Analyze, upgrade, patch: Spring Boot 2.6 on Java 8 to Spring Boot 4.2 on Java 27, scanned with Grype
- **[saa-patch-2-6-trivy-exec](https://github.com/dashaun-tanzu/saa-patch-2-6-trivy-exec)**<br>
  The same executive story for Spring Boot 2.6 upgrades and CVE patching, scanned with Trivy

## Upgrade with Application Advisor

Take real Spring applications from old Spring Boot and Java to the latest, one guided step at a time.

- **[saa-petclinic-demo](https://github.com/dashaun-tanzu/saa-petclinic-demo)**<br>
  Spring PetClinic from Java 8 and Spring Boot 2.7, upgraded step by step to the latest Spring Boot on a modern Java
- **[saa-petclinic-squashed-demo](https://github.com/dashaun-tanzu/saa-petclinic-squashed-demo)**<br>
  The same journey in one pass with `--squash`, measuring startup time and memory at each end
- **[advisor-pin-unpin-petclinic-demo](https://github.com/dashaun-tanzu/advisor-pin-unpin-petclinic-demo)**<br>
  Patch first, then upgrade to Spring Boot 4.1, tracking startup, memory, dependency, CVE, and pinned-dependency counts
- **[advisor-pin-unpin-demo](https://github.com/dashaun-tanzu/advisor-pin-unpin-demo)**<br>
  How version pins in the dependency tree behave when you patch and then upgrade
- **[saa-hello-world-1-5-demo](https://github.com/dashaun-tanzu/saa-hello-world-1-5-demo)**<br>
  A Spring Boot 1.5 application brought forward to today
- **[saa-hello-world-2-6-demo](https://github.com/dashaun-tanzu/saa-hello-world-2-6-demo)**<br>
  `--squash` from Spring Boot 2.6, finishing with a native image

## Fix CVEs and prove it

Patch every dependency, scan before and after, and watch the CVE count move.

- **[saa-patch-2-6-trivy-demo](https://github.com/dashaun-tanzu/saa-patch-2-6-trivy-demo)**<br>
  Spring Boot 2.6 to 4.1, then every dependency to its latest patch, with Trivy counting CVEs from the CycloneDX SBOM
- **[saa-cves-2-6-trivy-demo](https://github.com/dashaun-tanzu/saa-cves-2-6-trivy-demo)**<br>
  Application Advisor and Trivy on a Spring Boot 2.6 application
- **[saa-cves-1-5-demo](https://github.com/dashaun-tanzu/saa-cves-1-5-demo)**<br>
  Spring Boot 1.5 forward, with OWASP Dependency-Check reporting CVEs
- **[vuln-chain-3-4-14-demo](https://github.com/dashaun-tanzu/vuln-chain-3-4-14-demo)**<br>
  An image that scans clean in Trivy is still exploitable: one medium Spring CVE plus one container misconfiguration leaks production secrets (companion app: [hello-spring-boot-3-4-14](https://github.com/dashaun-tanzu/hello-spring-boot-3-4-14))
- **[recent-cve-news](https://github.com/dashaun-tanzu/recent-cve-news)**<br>
  Daily evidence of AI-assisted attacks: CVEs, ransomware, and 8-K disclosures, published by a Spring Boot app

## Run it across every repo

Application Advisor as a fleet: discover repositories, open upgrade pull requests, verify them, and track the results.

- **[advisor-verify-loop](https://github.com/dashaun-tanzu/advisor-verify-loop)**<br>
  The whole loop in one Spring Boot app: open upgrade pull requests, build with Maven, compare CVEs with Trivy, deploy and smoke test on Cloud Foundry, then merge what passes
- **[advisor-loop](https://github.com/dashaun-tanzu/advisor-loop)**<br>
  One pass over every repo in your GitHub orgs and GitLab groups, opening pull requests for what Advisor finds
- **[advisor-verify](https://github.com/dashaun-tanzu/advisor-verify)**<br>
  The other half: each bot pull request is built, deployed to a throwaway Cloud Foundry space, smoke tested, and reported back
- **[advisor-loop-dependencytrack](https://github.com/dashaun-tanzu/advisor-loop-dependencytrack)**<br>
  A CycloneDX SBOM per repository in Dependency-Track, so CVE counts drop as bot pull requests merge
- **[saa-concourse-pipelines-demo](https://github.com/dashaun-tanzu/saa-concourse-pipelines-demo)**<br>
  Self-hosted Concourse running Advisor across orgs, with a local Nexus proxy for Spring Enterprise artifacts
- **[advisor-mappings](https://github.com/dashaun-tanzu/advisor-mappings)**<br>
  Custom Advisor mappings for third-party libraries, so those dependencies stop blocking Spring Boot upgrades
- **[openrewrite-recipes](https://github.com/dashaun-tanzu/openrewrite-recipes)**<br>
  OpenRewrite YAML recipes for Maven: move Spring Boot to its latest patch release and add the Shibboleth repository

## Data and community

- **[gemfire-data-ingest-demo](https://github.com/dashaun-tanzu/gemfire-data-ingest-demo)**<br>
  Postgres and GemFire side by side, writing and reading the same dataset with zero tuning
- **[spring-office-hours](https://github.com/dashaun-tanzu/spring-office-hours)**<br>
  Show notes for [Spring Office Hours](https://springofficehours.io/): the news and demos, fresh every week
- **[newsletter-cli](https://github.com/dashaun-tanzu/newsletter-cli)**<br>
  A Spring Shell CLI that drafts the weekly newsletter from RSS, the Spring release calendar, YouTube, and GitHub

<br>

## About me

Husband, father of four, mediocre triathlete, and former professional cheerleader. I wrote *Pro Spring Boot 4*, I'm an Agentic AI Foundation Ambassador and a Testcontainers Champion, and I co-host Spring Office Hours every week. I'm deliberately practicing to build, run, and manage better software, faster.

[dashaun.com](https://dashaun.com) · [LinkedIn](https://www.linkedin.com/in/dashauncarter) · [YouTube](https://www.youtube.com/@dashaun) · [Coffee + Software](https://www.youtube.com/@coffeesoftware) · [Twitch](https://twitch.tv/javagrunt) · [X](https://x.com/dashaun) · [Spring Office Hours](https://springofficehours.io/)

Want a demo walked through for your team, or found something broken? Open an issue on the repo. I read them.
