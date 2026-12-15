# Alpine runtime pin

The `actions` and `dockerized` Taskfile baselines expect a tracked
`alpine-version.txt` in the repository root. Start with the repository's existing
Alpine runtime version, then switch its Dockerfile and runtime test in the same PR.

1. Declare `ARG ALPINE_VERSION` before the first `FROM`. Use
   `FROM alpine:${ALPINE_VERSION}` for the Alpine runtime stage. Keep other
   build stages and repository-specific package lists.
2. Read the file when calling Docker directly. The Taskfile build and push
   commands already pass the argument. A required argument with no default can
   be documented with `# check=skip=InvalidDefaultArgInFrom` in the Dockerfile
   parser directives.
3. Use an exact runtime test with
   `grep -Fx 'VERSION_ID={{ALPINE_VERSION}}' /etc/os-release`.
   The push task exports `ALPINE_VERSION` for the shared GitHub workflows. Pass the
   same value explicitly when running the test locally.

`task dependency:update` resolves the official Docker Hub `alpine:latest`
version and verifies the exact tag for Linux amd64 and arm64 before updating the
version file or resolving APK pins. Verify CI before merging. Repositories with
custom base-image or release logic should retain it, including Docker Terragrunt's
coordination with the published Docker Azure CLI base.
