# AGENTS.md

## Cursor Cloud specific instructions

### Repository state
- This repository currently contains only `README.md` (the GitHub "Hello World" tutorial scaffold). There is **no application code, no dependency manifests, and no build/test/lint tooling** yet.
- Because there is nothing to install, the startup update script is intentionally a no-op. When real source code and a dependency manifest are added (e.g. `package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, `pom.xml`), update the environment's update script to install those dependencies.

### Available toolchain (preinstalled on the VM)
- `git`, Node.js 22 + npm 10, Python 3.12 + pip, Go, Cargo (Rust), and Java 21 are already available. No language runtime installation is needed for typical additions.

### Running / testing
- There is no service to run and no test/lint/build commands defined. Once an application is added, document its dev run command (e.g. `npm run dev`) and test command here, and prefer running the development (not production) build.
- The "product" of this repo today is the git branch/commit/PR workflow itself; verifying the environment means confirming the toolchain and git operations work.
