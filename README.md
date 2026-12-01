![Build](https://github.com/defra/defra-docker-dotnetcore/actions/workflows/build-scan-push.yml/badge.svg)
![Nightly Scan](https://github.com/defra/defra-docker-dotnetcore/actions/workflows/nightly-scan.yml/badge.svg)
![Auto Update](https://github.com/defra/defra-docker-dotnetcore/actions/workflows/auto-update.yml/badge.svg)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_defra-docker-dotnetcore&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=DEFRA_defra-docker-dotnetcore)
[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_defra-docker-dotnetcore&metric=bugs)](https://sonarcloud.io/summary/new_code?id=DEFRA_defra-docker-dotnetcore)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_defra-docker-dotnetcore&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=DEFRA_defra-docker-dotnetcore)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_defra-docker-dotnetcore&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=DEFRA_defra-docker-dotnetcore)

# Docker .NET

This repository contains .NET parent Docker image source code for Defra.

The following table lists the versions of .NET available, and the parent image they are based on:

| .NET version | SDK version | Runtime version | Parent image    |
| ------------ |-------------|---------------- | --------------- |
| 8.0          | 8.0.428     | 8.0.34          | 8.0-alpine3.24 |
| 10.0          | 10.0.404     | 10.0.15          | 10.0-alpine3.24 |

Two parent images are created from this repository:

- `defradigital/dotnetcore`
- `defradigital/dotnetcore-development`

It is recommended that services use [multi-stage builds](https://docs.docker.com/develop/develop-images/multistage-build) to produce production and development images, each extending the appropriate parent, from a single Dockerfile.

The development image is based on the .NET SDK, whilst the production image is based on the .NET Runtime (including ASP.NET).

### Example file

An [example](./example) is provided to show how parent images can be extended for different types of services. These should be a good starting point for building .NET services conforming to Defra standards.

[`example/Dockerfile`](example/Dockerfile) - This is an example project that consumes the parent images created by this repository.

## Building a service on these images

### Multi-stage builds

A production image does not need the SDK, test projects or a watch command, whereas a development image does. Use one Dockerfile with a stage for each, so each can be targeted for its purpose:

- `development` extends `defradigital/dotnetcore-development`. It restores and builds the app and tests, and runs with `dotnet watch`.
- `production` extends `defradigital/dotnetcore`. It contains only the published output, with read-only application files, run as the non-root `dotnet` user.

The [example Dockerfile](example/Dockerfile) shows both. Points to note:

- **Use the same parent version for both stages**, set once with `ARG PARENT_VERSION`. The tag format is described under [Versioning](#versioning).
- **Restore from the project files first, then copy the source**, so the restore layer is cached until dependencies change.
- **Set `ENV TZ`** so container timestamps match the expected timezone.

### Pin the base image version

- **Pin the base image version.** Never depend on `latest`. An unpinned tag makes builds non-reproducible and can pull in changes you did not ask for.
- **Let a bot do the chasing.** Enable Dependabot for the `docker` ecosystem. Version bumps then arrive as pull requests and your test suite decides whether they are safe. Nobody should be watching this repository by hand.
- **Watch out for `ARG` in `FROM`.** Dependabot reads the tag literally, so `FROM defradigital/dotnetcore:${PARENT_VERSION}` is invisible to it and will never be updated. If you use Dependabot, write the version out in each `FROM` line instead. The small duplication across stages is worth it. (The example in this repository uses `ARG PARENT_VERSION` because this repository's own [auto-update](#automated-version-updates) workflow bumps it.)

### Run as a non-root user

Containers must run as a non-root user. The images provide a `dotnet` user. Switch to it with `USER dotnet` before the container's `CMD` runs so the process has the least privilege it needs. Both parent images already default to `USER dotnet`, so you only need to switch back after any step that temporarily uses `USER root`.

### File ownership and write permissions

Security scanners such as SonarQube flag application files that the running user can write to (see [SonarSource rule S6504](https://rules.sonarsource.com/docker/type/Security%20Hotspot/RSPEC-6504/)). A running process should not be able to modify its own application code, as this reduces the impact of a compromised process.

`COPY --chown=dotnet:dotnet` makes the running `dotnet` user the owner, which grants write access. `COPY` also preserves the source file permissions, so changing ownership alone does not reliably remove write access. To guarantee read-only application files in the **production** stage:

1. Copy files as `root` with `COPY --chown=root:root`.
2. Explicitly remove write permissions with `RUN chmod -R a-w /home/dotnet`.
3. Switch to the non-root user with `USER dotnet`.

Because the `dotnet` user neither owns the files nor has write permission, the application code is read-only at runtime. This is preferable to `chmod 755`, which still leaves the owner able to write.

```dockerfile
USER root
COPY --from=development --chown=root:root /home/dotnet/out/ ./
RUN chmod -R a-w /home/dotnet
USER dotnet
```

Any script the image runs, such as the example's `dev-entrypoint.sh`, should also be root-owned so the `dotnet` user cannot modify its own startup script.

> **Apply read-only ownership to the production stage only.** In the `development` stage keep `COPY --chown=dotnet:dotnet` and do **not** run `chmod -R a-w`. `dotnet watch`, builds, tests and coverage reports all need to write to the container filesystem, so a read-only development image breaks the inner loop. Scanners may flag the development stage for the missing `chmod`; that is acceptable for a local-only image.

> **Some processes legitimately need to write at runtime.** A service might write to a mounted `tmp` directory or a cache. Where this is required, define and secure those specific writable locations (for example a dedicated mounted volume) rather than making the whole application tree writable. Consider whether your service has this need before applying blanket read-only permissions.

### .dockerignore

A `.dockerignore` file is a security control as well as an optimisation. It stops local files such as `.env` and `.git` being copied into an image, and keeps images small. Every service should have one. As a minimum it should exclude `.git`, `.env` and local build output (`bin` and `obj`). Also list `.env` in `.gitignore` and commit a `.env.example` instead.

An [example `.dockerignore`](example/.dockerignore) is provided alongside the example Dockerfile. It does not exclude test projects, because the example `development` stage builds and runs them. They do not reach the production image, which contains only the published output.

### Bind mount source for reload

Where the application runs in a container during development, mount the source you want watched so `dotnet watch` picks up changes without a rebuild:

```yaml
volumes:
  - ./exampleService:/home/dotnet/exampleService
```

The Defra base images set `WORKDIR /home/dotnet`, so the application source lives under `/home/dotnet`. Mount only the project directory being watched, and do not mount `bin` or `obj`, because the host and the image can hold different platform binaries. If your service uses a different working directory, adjust the mount target to match your Dockerfile. A rebuild is still needed when dependencies change.

### Debugging in a Linux container

.NET services running in Linux containers are debugged with the `vsdbg` remote debugger. `vsdbg` is not part of the .NET SDK, so it must be present in the image. The `defradigital/dotnetcore-development` image already installs it (at `/vsdbg`), so services built on it do not need to add it. If you build on the plain Microsoft SDK image instead, install it yourself in the development stage:

```dockerfile
ADD https://aka.ms/getvsdbgsh /tmp/getvsdbgsh
RUN /bin/sh /tmp/getvsdbgsh -v latest -l /vsdbg && rm /tmp/getvsdbgsh
```

Commit debug configurations to `.vscode/launch.json` so they work from a clean clone.

#### VS Code

```json
{
  "name": ".NET Core Docker Attach",
  "type": "coreclr",
  "request": "attach",
  "processId": "${command:pickRemoteProcess}",
  "pipeTransport": {
    "pipeProgram": "docker",
    "pipeArgs": ["exec", "-i", "my-service-container"],
    "debuggerPath": "/vsdbg/vsdbg",
    "pipeCwd": "${workspaceRoot}",
    "quoteArgs": false
  },
  "sourceFileMap": {
    "/home/dotnet": "${workspaceFolder}"
  }
}
```

`my-service-container` must match the container name set in your Compose file. `sourceFileMap` maps a breakpoint in the editor to a line inside the container; get it wrong and breakpoints silently never bind.

#### Visual Studio

Visual Studio does not integrate with the WSL filesystem, so WSL users must clone the repository in Windows to debug using Visual Studio. Line endings must be preserved so scripts such as `dev-entrypoint.sh` still run in the Linux container. Commit a `.gitattributes` file so this applies to everyone rather than relying on each developer configuring their machine:

```
* text=auto eol=lf
```

(If the repository contains Windows-only scripts such as `.bat` or `.cmd` files, add an override for them, for example `*.bat text eol=crlf`.)

1. Start the container with `docker compose up --build`.
2. In Visual Studio, select `Debug -> Attach to process`.
3. Select `Docker (Linux Container)` for connection type.
4. Enter the container name in connection target.
5. Select the process matching the running application.
6. Select `Managed (.NET Core for Unix)` code type.

## Supported .NET versions

Services should use the latest LTS version of .NET.

As such, the maintained parent images will align to the versions of LTS still receiving security updates.

## Internal CA certificates

The image includes the certificate for the internal [CA](https://en.wikipedia.org/wiki/Certificate_authority) so that traffic can traverse the network without encountering issues.

## Versioning

Images should be tagged according to the Dockerfile version and the version of .NET on which the image is based. For example, for Dockerfile version `1.0.0` based on .NET `8.0`, the built image would be tagged `1.0.0-dotnetcore8.0`.

## CI/CD

On commit GitHub Actions will build both `dotnetcore` and `dotnetcore-development` images for the .NET versions listed in the [image-matrix.json](image-matrix.json) file, and perform a vulnerability scan, as described below. 

In addition a commit to the main branch will push the images to the `defradigital` organisation in Docker Hub using the version tag specified in the [JOB.env](JOB.env) file. This tag is bumped automatically by the auto-update workflow (see below).

The .NET version marked as latest in the [image-matrix.json](image-matrix.json) will be tagged as the latest image in Docker Hub.

## Image vulnerability scanning

A GitHub Action runs a nightly scan of the images published to Docker Hub using [Anchore Grype](https://github.com/anchore/grype/) and [Aqua Trivy](https://www.aquasec.com/products/trivy/), and every push to a branch scans the image before it can be released.

A build is only blocked by vulnerabilities that have a fix available, so unpatchable findings do not stop delivery. The nightly scan records every finding, fixable and unfixable, in a single tracking issue labelled `security-scan`.

For more details see [Image Scanning](IMAGE_SCANNING.md)

## Software Bill of Materials (SBOM)

On every push to `main`, each production image variant has an SBOM generated from its actual container contents using [Syft](https://github.com/anchore/syft) (via [anchore/sbom-action](https://github.com/anchore/sbom-action)), which is:

- submitted to this repository's Dependency graph, so vulnerable OS packages and runtime dependencies show up alongside Dependabot alerts, and
- uploaded as a downloadable workflow artifact for that run.

The image pushed to Docker Hub also carries the same SBOM as a build attestation (`docker buildx build --sbom=true`). You can inspect it directly from the published image without pulling it:

```
docker buildx imagetools inspect defradigital/dotnetcore:<tag> --format '{{json (index .SBOM "linux/amd64").SPDX}}'
```

### Retiring a version

Each supported .NET version submits its SBOM to the Dependency Graph under its own correlator
(`docker-image-dotnet-<version>`), and GitHub only ever shows the *latest* submission for a
given correlator. So if a version is simply deleted from [image-matrix.json](image-matrix.json)
once it drops out of LTS, nothing ever submits again for that correlator, and the Dependency
Graph (and any Dependabot alerts derived from it) would keep showing that version's packages
forever, frozen at whatever they were on its last build.

To retire a version cleanly, run [`scripts/retire-version.sh`](scripts/retire-version.sh) with
the .NET version, e.g. `./scripts/retire-version.sh 8.0`. It removes the version from
`image-matrix.json` and the table above, and submits an empty snapshot for that version's
correlator to clear it from the Dependency Graph. Review the resulting diff, then commit it and
open a PR as normal. Requires `jq` and an authenticated `gh` CLI.

## Automated version updates

The [auto-update](/.github/workflows/auto-update.yml) workflow runs nightly. It checks the .NET release metadata for new SDK and runtime releases on each supported channel, and when it finds one it opens a pull request that bumps the affected versions across the [image-matrix.json](image-matrix.json), [JOB.env](JOB.env), [Dockerfile](Dockerfile), [README.md](README.md) and the [example](example).

Because unfixable vulnerabilities no longer block a build (see [Image Scanning](IMAGE_SCANNING.md)), these pull requests normally pass the scan on their own. Once a reviewer approves, the PR merges automatically and the new images are published.

## Repository setup

The automation relies on a few repository settings:

- **Branch protection on `main`**: add `required-check` (from the build-scan-push workflow) as a required status check. It is a single, stable check that passes only when every image in the matrix has built and scanned cleanly, so it stays valid across version bumps. The individual matrix jobs are named per version and cannot be pinned directly.
- **Allow auto-merge**: enable it under *Settings → General → Pull Requests* so update PRs can merge once approved and green.
- **Pull request review**: keep review required. Update PRs still need a single human approval; the `required-check` gate is the security backstop.
- **`security-scan` label**: create it once. The nightly scan uses it to find and update its single tracking issue.
- **Secrets and variables**: `DOCKER_USERNAME`, `DOCKER_TOKEN`, `APP_ID`, `APP_PRIVATE_KEY` and the `PR_REVIEW_TEAM` variable are already configured and used by the workflows.

## Building images locally

To build the images locally, run:
```
docker build --no-cache --target <target> .
```
(where <target> is either `development` or `production`).

This will build an image using the default `BASE_VERSION` as set in the [Dockerfile](Dockerfile).

## Licence

THIS INFORMATION IS LICENSED UNDER THE CONDITIONS OF THE OPEN GOVERNMENT LICENCE found at:

<http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3>

The following attribution statement MUST be cited in your products and applications when using this information.

> Contains public sector information licensed under the Open Government license v3

### About the licence

The Open Government Licence (OGL) v3.0 was developed by the The National Archives to enable information providers in the public sector to license the use and re-use of their information under a common open licence.

It is designed to encourage use and re-use of information freely and flexibly, with only a few conditions.
