# NPM Publishing Setup

The `publish-npm` job in `ci.yml` publishes to npm with [trusted publishing](https://docs.npmjs.com/trusted-publishers). GitHub Actions proves its identity to npm for each release, so there is no `NPM_TOKEN` to create or rotate.

This replaces granular tokens that bypass 2FA. npm plans to [stop direct publishing with those tokens on February 28, 2027](https://github.blog/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/).

## Connect npm to this repository

You need to be a maintainer of the package and have 2FA enabled on your npm account.

### On npmjs.com

1. Open the package on npmjs.com and go to **Settings**.
2. Under **Trusted publishing**, select **GitHub Actions**.
3. Enter these values exactly. They are case-sensitive.

   | Field                | Value                  |
   | -------------------- | ---------------------- |
   | Organization or user | `sudsarkar13`          |
   | Repository           | `deno-mcp`             |
   | Workflow filename    | `ci.yml`               |
   | Environment name     | Leave empty            |
   | Allowed actions      | Turn on `npm publish`  |

4. Save.

### From a terminal

This does the same thing and needs npm 11.15.0 or later:

```bash
npm login
npm trust github @sudsarkar13/deno-mcp --file ci.yml --repo sudsarkar13/deno-mcp --allow-publish
```

A new connection expires if nothing is published through it within 2 days, so set it up just before a release. npm does not check the values until the first publish.

## After the first successful release

1. In the package settings, under **Publishing access**, select **Require two-factor authentication and disallow tokens**.
2. Revoke the old publish token at <https://www.npmjs.com/settings/~/tokens>.
3. Delete the unused GitHub secret:

   ```bash
   gh secret delete NPM_TOKEN --repo sudsarkar13/deno-mcp
   ```

## Troubleshooting

**`ENEEDAUTH` or `Unable to authenticate`**: the connection is missing, expired or does not match. Compare it with the table above. A connection cannot be edited, so delete it and create it again.

**Repository mismatch**: `repository.url` in `package.json` must point to `sudsarkar13/deno-mcp`.

After fixing the connection, choose **Re-run all jobs** on the release run. **Re-run failed jobs** does not work because the cleanup job has already deleted the build artifact.
