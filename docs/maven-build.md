# Standalone Maven build setup

The Courier reactor inherits from the shared Numou Maven parent published by `andalus-ai/numu`. Maven must be able to resolve that parent while reading the root POM, so declaring a repository only inside the Logistics POM is not sufficient for first-time parent resolution. Configure the Numou Core repository in Maven settings.

## Local Maven settings

Add the following server and active repository profile to `~/.m2/settings.xml`. Use a GitHub token with read access to the Numou Core Packages; do not commit credentials.

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0">
  <servers>
    <server>
      <id>numou-core-parent</id>
      <username>${env.GITHUB_ACTOR}</username>
      <password>${env.GITHUB_TOKEN}</password>
    </server>
  </servers>
  <profiles>
    <profile>
      <id>numou-core-packages</id>
      <repositories>
        <repository>
          <id>numou-core-parent</id>
          <url>https://maven.pkg.github.com/andalus-ai/numu</url>
          <releases><enabled>true</enabled></releases>
          <snapshots><enabled>true</enabled></snapshots>
        </repository>
      </repositories>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>numou-core-packages</activeProfile>
  </activeProfiles>
</settings>
```

Export `GITHUB_ACTOR` and `GITHUB_TOKEN` in the shell, then run:

```bash
mvn -s ~/.m2/settings.xml -B -ntp -f pom.xml -DskipTests validate
```

## Current dependency gate

- Shared parent: `tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT`, source `andalus-ai/numu/core/parent/pom.xml`, package repository `https://maven.pkg.github.com/andalus-ai/numu`.
- Foundation: `tech.kayys.numou:numou-foundation:0.1.0-SNAPSHOT`, built by the Numou Core reactor and published through its shared snapshot workflow. Verify it from a clean local Maven repository before compiling Logistics.
- Organization: `tech.kayys.numou:numou-organization-domain:0.1.0-SNAPSHOT` is still a declared Courier dependency. The current `andalus-ai/numou-organization` root POM inherits from the legacy `numou-framework` parent; its standalone build and package publication are not established. Do not guess a repository URL, substitute an artifact, or duplicate organization domain types in Logistics.

The `numou-core-parent` server ID above is deliberately separate from any other package server IDs. If the consuming build uses a different settings convention, keep the server ID and repository ID aligned.

## Verification sequence

1. Confirm Maven resolves the shared parent from an empty local repository.
2. Confirm `numou-foundation` resolves at the matching snapshot version.
3. Resolve the organization module through its owning repository or an explicitly approved contract extraction.
4. Run `mvn -B -ntp -f pom.xml -DskipTests validate`.
5. Run unit tests and then PostgreSQL/Testcontainers integration tests.

No build or test success is asserted by this document; it records the expected setup and remaining gates.