# Publishing Multi-Module Maven to Artifactory

A guide to publishing 20+ libraries from one Git repository to Artifactory, where each library has its own version and some libraries depend on others.

---

## Contents

1. [How the repo is laid out](#1-how-the-repo-is-laid-out)
2. [Parent `pom.xml`](#2-parent-pomxml)
3. [Library (submodule) `pom.xml`](#3-library-submodule-pomxml)
4. [Libraries that depend on other libraries](#4-libraries-that-depend-on-other-libraries)
5. [Credentials: `settings.xml`](#5-credentials-settingsxml)
6. [Deploying](#6-deploying)
7. [Releasing a new version of a library](#7-releasing-a-new-version-of-a-library)
8. [Troubleshooting](#8-troubleshooting)
9. [Quick reference](#9-quick-reference)

---

## 1. How the repo is laid out

```
libs/
├── pom.xml                  ← parent: shared config, versions, Artifactory, SCM
├── common/
│   └── pom.xml
├── logging/
│   └── pom.xml              ← depends on common
├── http-client/
│   └── pom.xml              ← depends on common, logging
└── ...                      ← 20+ libraries
```

**Key ideas**

| Concept | Where it lives |
|---|---|
| Artifactory URLs (`distributionManagement`) | Parent pom only |
| Git info (`scm`) | Parent pom only |
| Every library's version number | Parent pom, as properties |
| Which version each library depends on | Parent pom, `dependencyManagement` |
| Each library's own version | Its own pom (`<version>${lib.version}</version>`) |
| Username and token | `~/.m2/settings.xml` (never in Git) |

Each library ends up in Artifactory at its own path:

```
libs-release-local/com/example/common/1.2.0/common-1.2.0.jar
libs-release-local/com/example/logging/3.0.1/logging-3.0.1.jar
libs-release-local/com/example/libs-parent/1.0.0/libs-parent-1.0.0.pom
```

---

## 2. Parent `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>libs-parent</artifactId>
  <version>1.0.0</version>
  <packaging>pom</packaging>

  <!-- ===== All libraries in this repo ===== -->
  <modules>
    <module>common</module>
    <module>logging</module>
    <module>http-client</module>
    <!-- ... one line per library ... -->
  </modules>

  <!-- ===== One version per library: the single place to bump versions ===== -->
  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

    <common.version>1.2.0</common.version>
    <logging.version>3.0.1</logging.version>
    <http-client.version>2.4.0</http-client.version>
    <!-- ... -->
  </properties>

  <!-- ===== Lets libraries depend on each other without repeating versions ===== -->
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.example</groupId>
        <artifactId>common</artifactId>
        <version>${common.version}</version>
      </dependency>
      <dependency>
        <groupId>com.example</groupId>
        <artifactId>logging</artifactId>
        <version>${logging.version}</version>
      </dependency>
      <dependency>
        <groupId>com.example</groupId>
        <artifactId>http-client</artifactId>
        <version>${http-client.version}</version>
      </dependency>
      <!-- ... -->
    </dependencies>
  </dependencyManagement>

  <!-- ===== Where jars are published ===== -->
  <distributionManagement>
    <repository>
      <id>artifactory</id>
      <url>https://YOURCOMPANY.jfrog.io/artifactory/libs-release-local</url>
    </repository>
    <snapshotRepository>
      <id>artifactory</id>
      <url>https://YOURCOMPANY.jfrog.io/artifactory/libs-snapshot-local</url>
    </snapshotRepository>
  </distributionManagement>

  <!-- ===== Source code location (inherited as-is by every library) ===== -->
  <scm child.scm.connection.inherit.append.path="false"
       child.scm.developerConnection.inherit.append.path="false"
       child.scm.url.inherit.append.path="false">
    <connection>scm:git:https://github.com/yourorg/libs.git</connection>
    <developerConnection>scm:git:https://github.com/yourorg/libs.git</developerConnection>
    <url>https://github.com/yourorg/libs</url>
    <tag>HEAD</tag>
  </scm>

  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-deploy-plugin</artifactId>
        <version>3.1.2</version>
        <configuration>
          <!-- Upload only after every selected module builds successfully -->
          <deployAtEnd>true</deployAtEnd>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

### Notes on the parent

- **`<packaging>pom</packaging>`** means the parent produces no jar, only a pom.
- **The parent pom must be published too.** Every library's pom points to it, so consumers need it to resolve any library.
- **`distributionManagement`** is inherited by every library. Don't repeat it in submodules.
- **`scm`**
  - Only needed if you use `mvn release:...` (the release plugin). Plain `mvn deploy` never touches Git.
  - The three `child.scm...` attributes stop Maven from adding `/common`, `/logging`, etc. to the end of the URLs in each library. They need **Maven 3.6.1+** (`mvn -v`).
  - Don't add `<scm>` to submodules. They inherit it.
- **Keep the parent version stable.** Every library references it, so changing it means editing 20+ poms. Bump it only when the parent's shared config changes.

---

## 3. Library (submodule) `pom.xml`

Example: `logging/pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>com.example</groupId>
    <artifactId>libs-parent</artifactId>
    <version>1.0.0</version>          <!-- the PARENT's version -->
  </parent>

  <artifactId>logging</artifactId>
  <version>${logging.version}</version>  <!-- this library's own version -->

  <dependencies>
    <!-- Another library from this repo: no version needed -->
    <dependency>
      <groupId>com.example</groupId>
      <artifactId>common</artifactId>
    </dependency>
  </dependencies>
</project>
```

### Rules for every library pom

| Do | Don't |
|---|---|
| Reference the parent with its exact version | Use `${...}` in the `<parent>` version |
| Set `<version>${yourlib.version}</version>` | Repeat `distributionManagement` or `scm` |
| Leave out `<groupId>` (inherited) | Hard-code versions of sibling libraries |
| List sibling libraries without a version | Use `${project.version}` for a sibling (it means *this* library's version) |

> **Maven may warn** that `version` contains an expression. That's expected with this setup and works fine for building and deploying. If you'd rather avoid the warning, write the literal version in the library pom (e.g. `<version>3.0.1</version>`) and keep the parent property in sync with it.

### Keeping a module out of Artifactory

For test helpers, samples or internal tools:

```xml
<properties>
  <maven.deploy.skip>true</maven.deploy.skip>
</properties>
```

---

## 4. Libraries that depend on other libraries

### How Maven handles it

When you build from the root, Maven reads every library's dependencies and **builds them in the right order automatically**. The order in `<modules>` doesn't matter.

Run this to see the order Maven will use:

```bash
mvn validate
```

The "Reactor Build Order" printed at the start is that order.

### Regular dependency (thin jar) vs packed inside (fat jar)

| | Regular dependency (default) | Packed inside (shade / assembly plugin) |
|---|---|---|
| What's in `http-client.jar` | Only http-client's classes | http-client's **and** common's classes |
| Must `common` be published? | **Yes**, consumers download it separately | Only if someone uses it on its own |
| When `common` changes | Consumers can pick up a new `common` themselves | `http-client` **must** be bumped and redeployed to carry the fix |

For a libs repo, **regular dependencies are the normal choice.** Fat jars are for applications, not libraries, because they cause duplicate-class conflicts for consumers.

### The ripple rule

When you change a library that others depend on:

1. Bump the changed library's version.
2. Decide which dependent libraries should pick up the change, and bump their versions too.
3. Deploy all the bumped libraries together.

Example: you fix a bug in `common` and want `logging` and `http-client` to use the fix.

```
common       1.2.0 → 1.2.1
logging      3.0.1 → 3.0.2   (its pom now says it needs common 1.2.1)
http-client  2.4.0 → 2.4.1   (same)
```

To list who depends on a library:

```bash
# Shows each library's dependency tree; search the output for "common"
mvn dependency:tree -Dincludes=com.example:common
```

---

## 5. Credentials: `settings.xml`

In `~/.m2/settings.xml` (create it if it doesn't exist). **Never commit this file.**

```xml
<settings>
  <servers>
    <server>
      <id>artifactory</id>                 <!-- must match <id> in distributionManagement -->
      <username>YOUR_USERNAME</username>
      <password>YOUR_ACCESS_TOKEN</password>
    </server>
  </servers>
</settings>
```

- Use an **access token**, not your password (Artifactory → your profile → Generate Token).
- For CI, keep a separate settings file and pass it with `-s`, reading the secrets from environment variables:

```xml
<server>
  <id>artifactory</id>
  <username>${env.ARTIFACTORY_USER}</username>
  <password>${env.ARTIFACTORY_TOKEN}</password>
</server>
```

```bash
mvn -s ci-settings.xml clean deploy -pl common
```

---

## 6. Deploying

Run everything **from the repo root** (`libs/`).

### First time: publish everything

```bash
mvn clean deploy
```

Publishes the parent pom and every library (except ones with `maven.deploy.skip`).

### After that: publish only what changed

Because each library has its own version, **don't run a plain `mvn clean deploy` again.** Libraries whose version didn't change are already in Artifactory, and release versions usually can't be overwritten, so the build fails.

```bash
# One library
mvn clean deploy -pl common

# Several libraries (comma-separated, no spaces)
mvn clean deploy -pl common,logging,http-client

# Only the parent pom (after changing shared config); -N = don't go into modules
mvn clean deploy -N
```

### `-pl` and `-am`

| Flag | Meaning | Use when |
|---|---|---|
| `-pl lib-a` | Build and deploy only `lib-a` | Normal case |
| `-am` | Also build (**and deploy**) the libraries `lib-a` depends on | Only if those dependencies also have new versions |
| `-amd` | Also build (**and deploy**) libraries that depend on `lib-a` | Only if you bumped all of them too |

With `-pl` alone, Maven gets the unchanged sibling libraries from Artifactory (or your local `~/.m2`). They must already be published at the versions the parent pom lists.

### Snapshots

Versions ending in `-SNAPSHOT` (e.g. `1.3.0-SNAPSHOT`) go to `libs-snapshot-local` and **can** be redeployed any number of times. Use them for work in progress. Use plain versions (`1.3.0`) for real releases.

### Dry run

Check everything builds and tests pass without uploading:

```bash
mvn clean verify
```

---

## 7. Releasing a new version of a library

Step by step, for the "fix in `common`" example:

1. **Edit the versions in the parent pom's `<properties>`:**
   ```xml
   <common.version>1.2.1</common.version>
   <logging.version>3.0.2</logging.version>
   <http-client.version>2.4.1</http-client.version>
   ```
   (If library poms use literal versions instead of `${...}`, update those too.)

2. **Build and test everything** to make sure nothing else broke:
   ```bash
   mvn clean verify
   ```

3. **Deploy the bumped libraries:**
   ```bash
   mvn clean deploy -pl common,logging,http-client
   ```

4. **If the parent pom's shared config changed** (not just version properties), bump the parent version, update `<parent><version>` in every library, and deploy it too. Usually you can skip this.

   > Consumers don't read the parent's `<properties>` to find library versions. Each published library pom already records its dependencies' versions. So bumping only the version properties doesn't require republishing the parent.

5. **Commit and tag in Git:**
   ```bash
   git commit -am "Release common 1.2.1, logging 3.0.2, http-client 2.4.1"
   git tag common-1.2.1
   git tag logging-3.0.2
   git tag http-client-2.4.1
   git push && git push --tags
   ```

> **About the release plugin (`mvn release:prepare release:perform`):** it assumes the whole repo releases together, and asks for a version per module. With 20+ independently versioned libraries it gets awkward, so the manual flow above is usually easier. If your internal doc requires the release plugin, keep the `<scm>` block. Otherwise it's optional.

---

## 8. Troubleshooting

| Error / symptom | Likely cause | Fix |
|---|---|---|
| **401 Unauthorized** | Wrong username or token, or `<id>` in `settings.xml` doesn't match `distributionManagement` | Check both `<id>` values are `artifactory`; regenerate the token |
| **403 Forbidden** | No deploy permission, **or** that release version already exists | Ask for deploy rights; or bump the version, deploy only changed libraries with `-pl` |
| **409 Conflict** | Release version already exists, or a snapshot was sent to the release repo (or the reverse) | Bump the version; check the version suffix matches the repo |
| **405 Method Not Allowed** | URL points at a virtual or remote repo | Use the `-local` repo |
| `Could not resolve dependencies ... com.example:common:jar:1.2.1` | A sibling library's version isn't published yet | Deploy it in the same command: `-pl common,logging` |
| `Non-resolvable parent POM` | Parent version in a library doesn't match the actual parent, or parent not published | Fix `<parent><version>`; run `mvn deploy -N` |
| SCM URLs end in `/common`, `/logging` | Missing `child.scm...` attributes, or Maven older than 3.6.1 | Add the attributes; upgrade Maven |
| Some libraries uploaded, then the build failed | Upload happened per module | Make sure `deployAtEnd` is `true` in the parent |
| "version contains an expression" warning | Using `${lib.version}` in a library's `<version>` | Harmless; or switch to literal versions |

Check what a library actually inherited:

```bash
mvn help:effective-pom -pl logging
```

---

## 9. Quick reference

```bash
# Build and test everything, no upload
mvn clean verify

# Show build order of all libraries
mvn validate

# First-ever publish of everything
mvn clean deploy

# Publish specific libraries
mvn clean deploy -pl common,logging

# Publish only the parent pom
mvn clean deploy -N

# Use a custom settings file (CI)
mvn -s ci-settings.xml clean deploy -pl common

# See who depends on a library
mvn dependency:tree -Dincludes=com.example:common

# See a library's final, merged pom
mvn help:effective-pom -pl logging
```

**Release checklist**

- [ ] Bump the changed library's version in the parent `<properties>`
- [ ] Bump libraries that depend on it, if they should pick up the change
- [ ] `mvn clean verify` passes
- [ ] `mvn clean deploy -pl <changed libraries>`
- [ ] Commit, tag, push
