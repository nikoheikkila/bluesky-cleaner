# Security Policy

## Supported Versions

Bluesky Cleaner has no releases. The only supported version is the latest commit on `main`, which
CI deploys automatically. Fixes land on `main`; older commits are not patched.

## Reporting a Vulnerability

**Do not open a public issue, pull request or discussion for a security problem.**

Report it privately through GitHub's
[private vulnerability reporting](https://github.com/nikoheikkila/bluesky-cleaner/security/advisories/new)
(the **Report a vulnerability** button on the repository's **Security** tab).

Please include:

- what the problem is and what an attacker could do with it;
- the affected file, workflow or configuration, with a commit hash if you can;
- steps or a proof of concept to reproduce it;
- any suggested fix.

Never include a real credential, app password or token in a report. If you found one exposed,
say where, not what it is.

## What to Expect

This is a personal project maintained in spare time, so these are goals, not guarantees:

- acknowledgement within **7 days**;
- an initial assessment within **14 days**;
- a fix or mitigation for confirmed issues as soon as practical, usually within **90 days**.

Once a fix is deployed, the advisory is published and you are credited, unless you prefer to stay
anonymous. Please keep the issue private until then.

## Scope

In scope:

- the Worker's source code in `src/`;
- the handling of the Bluesky app password and other Worker secrets;
- the GitHub Actions workflows in `.github/workflows/`, including the deploy job and its use of
  Cloudflare credentials;
- dependency and toolchain configuration (`package.json`, `bun.lock`, `mise.toml`, `mise.lock`,
  `renovate.json5`);
- anything that could let someone other than the account owner delete, keep or change records, or
  read secrets.

Out of scope:

- vulnerabilities in Bluesky, the AT Protocol, Cloudflare Workers or GitHub themselves: report
  those to the respective vendor;
- vulnerabilities in third-party dependencies with no demonstrated impact on this project: report
  those upstream (Renovate keeps dependencies current);
- the intended behaviour documented in the [README](README.md), such as the permanent deletion of
  records older than one year;
- denial-of-service, spam or social-engineering attacks.

## Safe Harbour

Good-faith research that follows this policy is welcome. Do not test against the live Bluesky
account or the deployed Worker, do not access or modify data that is not yours, and stop and report
as soon as you find something. The project's tests run against a fake Bluesky server
(`task test`), which is the right place to try things out.
