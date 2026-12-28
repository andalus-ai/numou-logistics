# Standalone Maven build setup

The Courier reactor inherits from the shared Numou Maven parent and consumes shared Core, Organization, and Identity artifacts. The parent POM must be resolvable before Maven can read the root project model; configure authenticated repository access in Maven settings as well as in the project POM.

## Verified upstream coordinates and ownership

| Artifact | Coordinate | Owning repository | Maven repository |
|---|---|---|---|
| Shared build parent | `tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT` | `andalus-ai/numu` (`core/parent`) | `https://maven.pkg.github.com/andalus-ai/numu` |
| Foundation domain | `tech.kayys.numou:numou-foundation:0.1.0-SNAPSHOT` | `andalus-ai/numu` (`core/foundation`) | Core |
| Ecosystem domain | `tech.kayys.numou:numou-ecosystem-domain:0.1.0-SNAPSHOT` | `andalus-ai/numu` (`core/ecosystem`) | Core |
| Organization domain | `tech.kayys.numou:numou-organization-domain:0.1.0-SNAPSHOT` | `andalus-ai/numou-organization` | `https://maven.pkg.github.com/andalus-ai/numou-organization` |
| Identity domain (transitive through Organization) | `tech.kayys.numou:numou-identity-domain:0.1.0-SNAPSHOT` | `andalus-ai/numou-identity` | `https://maven.pkg.github.com/andalus-ai/numou-identity` |

The Organization repository's current `main` POM defines the standalone reactor, the `numou-organization-domain` artifact, and GitHub Packages distribution target. Its `maven-verify` workflow currently fails at the package-credential setup step because `NUMOU_PACKAGES_READ_TOKEN` is not configured; the Maven build step is skipped. Therefore artifact publication and remote package availability are **not yet verified**. Do not treat the declared coordinate as proof that the snapshot is already published.

The Organization domain POM directly depends on Foundation, Ecosystem Domain, and Identity Domain. Logistics therefore declares Core, Organization, and Identity package repositories. No Logistics-owned copy of Organization or Identity types is permitted.

## Local Maven settings

Create `~/.m2/settings.xml` with the repository IDs matching the POM and workflow. Use a GitHub token with read access to the three package repositories; never commit credentials.

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0">
  <servers>
    <server><id>numou-core</id><username>${env.GITHUB_ACTOR}</username><password>${env.NUMOU_PACKAGES_READ_TOKEN}</password></server>
    <server><id>numou-organization</id><username>${env.GITHUB_ACTOR}</username><password>${env.NUMOU_PACKAGES_READ_TOKEN}</password></server>
    <server><id>numou-identity</id><username>${env.GITHUB_ACTOR}</username><password>${env.NUMOU_PACKAGES_READ_TOKEN}</password></server>
  </servers>
  <profiles>
    <profile>
      <id>numou-packages</id>
      <repositories>
        <repository><id>numou-core</id><url>https://maven.pkg.github.com/andalus-ai/numu</url><releases><enabled>true</enabled></releases><snapshots><enabled>true</enabled></snapshots></repository>
        <repository><id>numou-organization</id><url>https://maven.pkg.github.com/andalus-ai/numou-organization</url><releases><enabled>true</enabled></releases><snapshots><enabled>true</enabled></snapshots></repository>
        <repository><id>numou-identity</id><url>https://maven.pkg.github.com/andalus-ai/numou-identity</url><releases><enabled>true</enabled></releases><snapshots><enabled>true</enabled></snapshots></repository>
      </repositories>
    </profile>
  </profiles>
  <activeProfiles><activeProfile>numou-packages</activeProfile></activeProfiles>
</settings>
```

Export `GITHUB_ACTOR` and `NUMOU_PACKAGES_READ_TOKEN`, then run:

```bash
mvn -s ~/.m2/settings.xml -B -ntp -f pom.xml -DskipTests validate
mvn -s ~/.m2/settings.xml -B -ntp -f pom.xml verify
```

## CI

The Logistics `.github/workflows/maven-verify.yml` workflow uses the repository secret `NUMOU_PACKAGES_READ_TOKEN`. Configure that secret with package-read permission for Numou Core, Organization, and Identity. The workflow deliberately fails early with a clear message when the secret is absent; it does not silently skip package resolution or tests.

## Verification gates

1. Confirm the token can read all three GitHub Packages repositories.
2. Ensure matching `0.1.0-SNAPSHOT` artifacts have actually been published by Core, Organization, and Identity owners.
3. Run Maven validate from an empty local repository to expose missing parents/BOMs/artifacts.
4. Run unit tests and PostgreSQL/Testcontainers integration tests through `mvn verify`.
5. Record actual CI result and dependency resolution evidence. Do not report success based only on POM declarations.

No successful Maven build, test run, or package publication is claimed by this document.
