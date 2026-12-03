# Releases

## Verify the candidate

```sh
npm test
npm run verify:release
node scripts/verify-release.mjs --docker
```

The release checks use temporary databases, generated books, and loopback ports. The Node check covers setup, permissions, invitations, browser sessions, shared files, and backup/restore. The Docker check builds the image and tests its packaging and setup. Both remove their fixtures when finished. Docker retains its normal build cache.

Also run the Worker tests when shared handlers or Worker behavior change. Test catalog changes against disposable instances of the affected provider. See [CONTRIBUTING.md](CONTRIBUTING.md).

Exercise sign-in, reading plans, discussions, the journal, and the browser reader. Check console errors and use fictional data in published screenshots.

## Review the source

- Inspect the complete diff and run a secret scan, such as `gitleaks dir --redact .`.
- Exclude runtime data, local configuration, credentials, and private Git history.
- Check source links in `src/accounts.mjs`, `Dockerfile`, `public/index.html`, and `package.json`.
- Retain `LICENSE`, `NOTICE.md`, `THIRD_PARTY_NOTICES.md`, and the vendored licenses. Verify checksums when updating a library.
- Update setup instructions and API docs for changed behavior.

## Publish

Push the reviewed commit and check that GitHub Actions passes. Tag releases only after verification. A private repository stays private until the maintainer explicitly requests the visibility change.

Before making the repository public, review branch protections, Discussions, and the support links. After changing visibility, enable private vulnerability reporting, secret scanning, and push protection if GitHub did not make them available while private. Check that the default source URL is accessible to users of a deployed instance.
