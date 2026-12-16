# Deploy to Heaven

> **Legacy action.** Version 1 pushes to a Computer on the previous Heaven service. It requires that service’s SSH deployment protocol. Do not configure it for a new project or supply a project API key as the SSH key.

[Heaven](https://heaven.dev) now provides fast, reliable, and cheap sandboxes for coding agents. A sandbox can build and test a commit and serve a [web preview](https://heaven.dev/docs/previews) while it runs. Closing a shell leaves the sandbox running. A preview expires and is unsuitable as a production deployment target.

## Build and test with GitHub Actions

1. Connect your repository to a funded [Heaven project](https://heaven.dev/projects). A project owner should review the repository and runner settings.
2. Copy the **runs-on** value shown for that repository into the build job of your existing workflow. Keep your checkout, build and test steps. Remove the v1 deploy step from the new workflow.
3. Upload the [artifacts](https://heaven.dev/docs/files#runners) you want to keep before the job ends. Each job gets a fresh runner and its local disk is discarded.
4. Send any production release to a separately configured deployment target. Verify the release before retiring the old workflow.

See [usage pricing](https://heaven.dev/docs/spending) and the [sandbox quickstart](https://heaven.dev/docs/getting-started).

## Existing v1 workflows

The v1 interface and script remain available in this repository for existing users. Check [legacy service availability](https://pools.heaven.dev/) and [export saved data](https://pools.heaven.dev/docs/snapshots#export) while access remains available. Keep a copy of the deployed revision and any application data outside that service. For help, contact support@heaven.dev.

[License](LICENSE)
